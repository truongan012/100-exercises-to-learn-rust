# Nội dung thay đổi trong

Hãy dành một chút thời gian để suy nghĩ về chữ ký của `Sender`'s `send`:

```rust
impl<T> Sender<T> {
    pub fn send(&self, t: T) -> Result<(), SendError<T>> {
        // [...]
    }
}
```

`send` nhận `&self` làm đối số.
Nhưng rõ ràng nó đang gây ra một mutation: nó đang thêm một tin nhắn mới vào channel.
Thú vị hơn, `Sender` có thể clone: chúng ta có thể có nhiều instance của `Sender`
thử sửa đổi trạng thái channel **cùng lúc** từ các thread khác nhau.

Điều này là thuộc tính quan trọng mà chúng ta đang sử dụng để xây dựng kiến trúc client-server. Nhưng tại sao lại như vậy? Nó có vi phạm các quy tắc của Rust về borrowing sao? Làm thế nào để chúng ta thực hiện mutation qua một _reference không thay đổi_?

## Thay vì tham chiếu không thay đổi là tham chiếu chia sẻ

Khi chúng ta giới thiệu borrow-checker, chúng ta đã đặt tên cho hai loại reference mà ta có thể có trong Rust:

- Reference không thay đổi (`&T`)
- Reference có thể thay đổi (`&mut T`)

Cách gọi chính xác hơn cho chúng là:

- Tham chiếu chia sẻ (`&T`)
- Tham chiếu độc quyền (`&mut T`)

Mental model "không thay đổi/có thể thay đổi" là một mô hình giúp ích cho hầu hết các trường hợp, và là một cách tốt để bắt đầu với Rust. Nhưng nó không phải là toàn bộ câu chuyện, như bạn vừa thấy: `&T` thực ra không đảm bảo dữ liệu nó trỏ đến là không thay đổi.
Đừng lo toan, Rust vẫn đang giữ các cam kết của nó.
Chỉ là các thuật ngữ này hơi phức tạp hơn chúng có vẻ lúc đầu.

## `UnsafeCell`

Khiever một kiểu cho phép bạn thay đổi dữ liệu qua một reference chia sẻ, bạn đang xử lý **nội bộ mutability**.

Mặc định, compiler Rust giả định rằng reference chia sẻ là không thay đổi. Compiler **tối ưu hóa code** dựa trên giả định này.
Compiler có thể sắp xếp lại các hoạt động, cache giá trị, và làm mọi thứ kỳ diệu khác để làm code của bạn nhanh hơn.

Bạn có thể nói với compiler "Không, reference chia sẻ này thực sự là thay đổi" bằng cách bọc dữ liệu trong một `UnsafeCell`.
Mỗi khi bạn thấy một kiểu cho phép nội bộ mutability, bạn có thể chắc chắn rằng `UnsafeCell` tham gia trực tiếp hoặc gián tiếp.

Sử dụng `UnsafeCell`, con trỏ thô và code `unsafe`, bạn có thể thay đổi dữ liệu qua reference chia sẻ.

Hãy làm rõ điều gì: `UnsafeCell` không phải là phép màu cho phép bạn bỏ qua borrow-checker! Code `unsafe` vẫn chịu sự kiểm soát của các quy tắc của Rust về borrowing và aliasing.
Đó là một (tiến bộ) công cụ mà bạn có thể sử dụng để xây dựng **các abstraction an toàn** mà an toàn của chúng không thể được biểu diễn trực tiếp trong hệ thống kiểu của Rust. Mỗi khi bạn sử dụng từ khóa `unsafe`, bạn đang nói với compiler: "Tôi biết mình đang làm gì, tôi sẽ không vi phạm các invariant của bạn, tin tưởng tôi."

Mỗi khi bạn gọi một hàm `unsafe`, sẽ có tài liệu giải thích **điều kiện an toàn** của nó: dưới các điều kiện nào an toàn để thực hiện `unsafe` block của nó. Bạn có thể tìm chúng cho `UnsafeCell` trong [tài liệu của `std`](https://doc.rust-lang.org/std/cell/struct.UnsafeCell.html).

Chúng ta sẽ không sử dụng `UnsafeCell` trực tiếp trong khóa học này, cũng như không viết code `unsafe`. Nhưng rất quan trọng để biết nó tồn tại, lý do nó tồn tại và cách nó liên quan đến các kiểu bạn sử dụng mỗi ngày trong Rust.

## Các ví dụ quan trọng

Đi qua một vài loại `std` quan trọng sử dụng nội bộ mutability.
Đây là các kiểu mà bạn sẽ gặp khá thường xuyên trong code Rust, đặc biệt là nếu bạn nhìn bên trong các thư viện bạn sử dụng.

### Đếm tham chiếu

`Rc` là một con trỏ đếm tham chiếu.
 Nó bọc quanh một giá trị và theo dõi xem có bao nhiêu reference đến giá trị đó tồn tại.
 Khi reference cuối cùng bị drop, giá trị sẽ được giải phóng.
 Giá trị bọc trong `Rc` là không thay đổi: bạn chỉ có thể lấy reference chia sẻ đến nó.

```rust
use std::rc::Rc;

let a: Rc<String> = Rc::new("My string".to_string());
// Chỉ tồn tại một reference đến dữ liệu string.
assert_eq!(Rc::strong_count(&a), 1);

// Khi chúng ta gọi `clone`, dữ liệu string không được sao chép!
// Thay vào đó, con số đếm reference cho `Rc` được tăng.
let b = Rc::clone(&a);
assert_eq!(Rc::strong_count(&a), 2);
assert_eq!(Rc::strong_count(&b), 2);
// ^ Cả `a` và `b` trỏ đến cùng dữ liệu string
//   và chia sẻ cùng con số đếm reference.
```

`Rc` sử dụng `UnsafeCell` bên trong để cho phép reference chia sẻ tăng và giảm con số đếm reference.

### `RefCell`

`RefCell` là một trong những ví dụ phổ biến nhất về nội bộ mutability trong Rust.
 Nó cho phép bạn thay đổi giá trị bọc trong `RefCell` mặc dù bạn chỉ có reference không thay đổi đến chính `RefCell` chính nó.

 Điều này thực hiện qua **kiểm soát borrow lúc runtime**.
 `RefCell` theo dõi số (và loại) reference đến giá trị nó chứa tại thời gian chạy. Nếu bạn cố gắng borrow giá trị có thể thay đổi mà nó đã được borrow không thay đổi rồi, chương trình sẽ panic, đảm bảo rằng các quy tắc borrowing của Rust luôn được tuân thủ.

```rust
use std::cell::RefCell;

let x = RefCell::new(42);

let y = x.borrow(); // Immutable borrow
let z = x.borrow_mut(); // Panics! Có một immutable borrow đang hoạt động.
```
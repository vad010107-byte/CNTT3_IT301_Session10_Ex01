PHÂN TÍCH LỖI LỚP BOXSTACK
1. Chạy tay kịch bản với mã nguồn hiện tại

Mã nguồn hiện tại sử dụng append() để thêm thùng vào cuối list nhưng lại sử dụng pop(0) để lấy thùng ở đầu list.

Diễn biến:

Thao tác	_items	Giá trị trả về
Khởi tạo	[]	Không có
push(TH01)	[TH01]	Không có
push(TH02)	[TH01, TH02]	Không có
push(TH03)	[TH01, TH02, TH03]	Không có
peek()	[TH01, TH02, TH03]	TH01
pop()	[TH02, TH03]	TH01
peek()	[TH02, TH03]	TH02
pop()	[TH03]	TH02
pop()	[]	TH03
peek()	[]	IndexError: list index out of range

Kết luận: Mã hiện tại coi phần tử đầu tiên của list là thùng trên cùng. Vì vậy, TH01 được lấy ra trước TH02 và TH03, trái với nguyên tắc LIFO.

2. Vị trí đỉnh ngăn xếp

Mã hiện tại:

push() sử dụng append(box): thêm phần tử ở cuối list.
pop() sử dụng pop(0): lấy phần tử ở đầu list.
peek() sử dụng self._items[0]: xem phần tử ở đầu list.

Như vậy, push và pop đang hoạt động ở hai đầu khác nhau.

Để đảm bảo nguyên tắc LIFO (Last In, First Out), push, pop và peek phải cùng thao tác tại một đầu của list.

Giải pháp:

Đặt đỉnh ngăn xếp ở cuối list.
push() sử dụng append(box).
pop() sử dụng pop().
peek() sử dụng self._items[-1].

Khi đó, phần tử được thêm sau cùng sẽ được lấy ra trước.

3. Phân tích độ phức tạp Big-O
Mã hiện tại

Đỉnh được lấy ở đầu list bằng pop(0).

Với n phần tử, mỗi lần pop phải dịch chuyển n - 1 tham chiếu trong list.

push(): O(1) trung bình.
pop(): O(n).
peek(): O(1).
is_empty(): O(1).
size(): O(1).

Lấy hết n thùng:

Số tham chiếu phải dịch chuyển: (n-1) + (n-2) + ... + 1.
Tổng số tham chiếu: n(n-1)/2.
Độ phức tạp: O(n²).
Sau khi sửa

Đỉnh được đặt ở cuối list.

push(): O(1) trung bình.
pop(): O(1) trung bình.
peek(): O(1).
is_empty(): O(1).
size(): O(1).

Lấy hết n thùng:

Mỗi lần pop() thực hiện tại cuối list.
Không cần dịch chuyển các phần tử còn lại.
Tổng thời gian: O(n).

Đây là cách cài đặt phù hợp khi kho có hàng nghìn hoặc hàng trăm nghìn thùng.

4. Lỗi peek() trên ngăn xếp rỗng

Mã hiện tại:

python
def peek(self):
    return self._items[0]


Khi list rỗng, truy cập phần tử ở vị trí 0 sẽ gây lỗi mặc định:

IndexError: list index out of range

Thông báo này không đúng với đặc tả của lớp BoxStack.

Cách sửa:

python
def peek(self):
    if self.is_empty():
        raise IndexError("ngăn xếp rỗng")
    return self._items[-1]


Như vậy, khi ngăn xếp rỗng, peek() sẽ báo chính xác:

IndexError: ngăn xếp rỗng

5. Các thứ tự lấy thùng có thể xảy ra

Giả sử có ba thùng TH01, TH02, TH03 và thứ tự push cố định là TH01, TH02, TH03.

Với ngăn xếp LIFO, các thứ tự lấy ra có thể xảy ra là:

TH03, TH02, TH01
TH02, TH03, TH01
TH02, TH01, TH03
TH01, TH03, TH02
TH01, TH02, TH03

Đây là toàn bộ 5 hoán vị hợp lệ của ngăn xếp với thứ tự đầu vào TH01, TH02, TH03.

Lưu ý: TH01, TH02, TH03 hoàn toàn có thể xảy ra nếu nhân viên xếp và lấy xen kẽ:

text
push(TH01)
pop()       -> TH01
push(TH02)
pop()       -> TH02
push(TH03)
pop()       -> TH03


Tuy nhiên, nếu cả ba thùng đã được push trước khi bắt đầu pop thì thứ tự lấy bắt buộc là TH03, TH02, TH01.

6. Bốn bộ dữ liệu kiểm thử
Test 1: Ngăn xếp rỗng

Thao tác:

python
stack = BoxStack()


Kết quả mong đợi:

stack.is_empty() trả về True.
stack.size() trả về 0.
stack.pop() báo IndexError("ngăn xếp rỗng").
stack.peek() báo IndexError("ngăn xếp rỗng").
Test 2: Ngăn xếp có một thùng

Thao tác:

python
stack = BoxStack()
stack.push("TH01")


Kết quả mong đợi:

stack.peek() trả về TH01.
stack.pop() trả về TH01.
stack.is_empty() trả về True.
stack.size() trả về 0.
Test 3: Push sau khi đã pop

Thao tác:

python
stack = BoxStack()
stack.push("TH01")
stack.pop()
stack.push("TH02")


Kết quả mong đợi:

stack.peek() trả về TH02.
stack.pop() trả về TH02.
stack.is_empty() trả về True.
Test 4: Peek liên tiếp hai lần

Thao tác:

python
stack = BoxStack()
stack.push("TH01")
stack.push("TH02")

first = stack.peek()
second = stack.peek()


Kết quả mong đợi:

first = TH02.
second = TH02.
stack.size() vẫn bằng 2.
stack.is_empty() trả về False.

Điều này chứng minh peek() chỉ xem phần tử trên cùng, không lấy phần tử ra khỏi ngăn xếp.

7. Nếu chuyển sang cài đặt bằng chuỗi nút

Nếu sử dụng Linked List (danh sách liên kết), nên đặt đỉnh ngăn xếp tại head.

Lý do:

Thêm nút tại head có độ phức tạp O(1).
Xóa nút tại head có độ phức tạp O(1).
Xem nút tại head có độ phức tạp O(1).
Không phải duyệt qua toàn bộ danh sách để tìm phần tử cuối.

Nếu đặt đỉnh ở tail, việc xóa phần tử cuối trong danh sách liên kết đơn thường phải duyệt từ head để tìm nút đứng trước tail, dẫn đến O(n).

Máy quét không cần sửa gì nếu lớp BoxStack vẫn giữ nguyên giao diện công khai:

push(box)
pop()
peek()
is_empty()
size()

Đây là lợi ích của ADT: người sử dụng chỉ cần quan tâm đến các thao tác được cung cấp, không cần biết cấu trúc dữ liệu bên trong được cài đặt bằng list hay linked list.

8. Kết luận

Nguyên nhân chính của lỗi là việc đặt đỉnh ngăn xếp không thống nhất: push ở cuối list nhưng pop và peek ở đầu list.

Ngoài ra, peek() chưa kiểm tra trạng thái rỗng nên phát sinh thông báo lỗi mặc định của Python.

Giải pháp là đặt đỉnh ở cuối list, sử dụng append(), pop() và truy cập phần tử -1. Đồng thời kiểm tra ngăn xếp rỗng trước khi thực hiện pop() và peek().

Sau khi sửa, lớp BoxStack đáp ứng nguyên tắc LIFO, đúng thông báo lỗi và có hiệu năng O(1) trung bình cho push/pop, O(n) cho việc lấy hết ngăn xếp.
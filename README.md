# Tin học 10 – Kết nối tri thức: Bài tập Python (Bài 16–32)

Lời giải tự viết theo các mục Thực hành (TH), Luyện tập (LT), Vận dụng (VD) trong [SGK, chủ đề 5](https://sachgiaokhoa.aistudybuddy.net/sach-online/lop-10/tin-hoc-10/). Chỉ ghi nhãn ngắn, không chép nguyên văn đề. Mỗi khối Python chạy riêng; nhập dữ liệu đúng kiểu nếu không có yêu cầu kiểm tra. Các câu nhận biết lỗi có dòng lỗi được chú thích. Không bao gồm mọi câu hỏi xen kẽ lý thuyết hay sách bài tập.

## Bài 16 – Ngôn ngữ lập trình bậc cao và Python (tr. 86–90)

### TH – Chương trình đầu tiên
```python
print('Xin chào!')
```

### LT 1 – Tính biểu thức
```python
print(10 + 13)       # 23
print(20 - 7)        # 13
print(3 * 10 - 16)   # 14
print(12 / 5 + 13 / 6)
```

### LT 2 – Sửa cú pháp
```python
# 3 + * 5: SyntaxError, thừa toán tử.
print(3 + 5)
# Dùng hai loại dấu nháy để tránh kết thúc chuỗi sớm.
print('Bạn tên là "Nguyễn Việt Anh"')
```

### LT 3 – In kết quả và văn bản
```python
print('1 x 3 x 5 x 7 =', 1 * 3 * 5 * 7)
print('Bạn Hoa năm nay 16 tuổi.')
```

### VD 1 – Xâu nhiều dòng
```python
# Minh họa bằng văn bản tự viết.
print('''Học Python
Luyện tập mỗi ngày
Tiến bộ từng bước''')
```

### VD 2 – Bảng nhân
```python
# Cách ngắn, dùng vòng lặp sẽ học ở Bài 20.
for a in range(1, 11):
    for b in range(1, 11):
        print(a, 'x', b, '=', a * b)
    print()
```

## Bài 17 – Biến và lệnh gán (tr. 91–96)

### TH 1 – Biểu thức số học
```python
print((1+2+3+4+5+6+7+8+9+10)**3)
print(1/2 + 1/3 + 1/4 + 1/5)
x, y = 2, 5
print((x+y)*(x**2+y**2-1))
a, b, c = 2, 3, 4
print((a+b+c)*(a+b-c))
```

### TH 2 – Hình tròn
```python
r = 4.5
pi = 3.14
print('Chu vi:', 2*pi*r)
print('Diện tích:', pi*r**2)
```

### LT 1 – Tên biến
```python
# 123a = x + 1: SyntaxError vì bắt đầu bằng chữ số.
x = 1
a123 = x + 1
print(a123)
```

### LT 2 – Nhân và nối xâu
```python
print('đồ rê mi '*3 + 'pha son la si đô '*2)
```

### VD 1 – Đổi đơn vị thời gian
```python
ss = 684500
ngay = ss // 86400
gio = ss % 86400 // 3600
phut = ss % 3600 // 60
giay = ss % 60
print(ss, 'giây =', ngay, 'ngày', gio, 'giờ', phut, 'phút', giay, 'giây')
```

### VD 2 – Hoán đổi
```python
x, y = 10, 7
print(x, y)  # 10 7
x, y = y, x
print(x, y)  # 7 10
```

## Bài 18 – Các lệnh vào ra đơn giản (tr. 97–100)

### TH 1 – Tổng ba số
```python
m = int(input('m = '))
n = int(input('n = '))
p = int(input('p = '))
print(m+n+p)
```

### TH 2 – Họ tên và tuổi
```python
ten = input('Họ tên: ')
tuoi = int(input('Tuổi: '))
print('Bạn', ten, tuoi, 'tuổi.')
```

### LT 1 – Chuyển kiểu
```python
# int('12+45'): ValueError (không phải chuỗi số nguyên).
print(float(123.56))  # hợp lệ
# float('123,5.5'): ValueError (sai định dạng số).
```

### LT 2 – Nhập số thực
```python
# input() trả về str; float() chuyển sang số thực.
x = float(input('Nhập x: '))
print(x, type(x))
```

### VD 1 – Đổi giây từ bàn phím
```python
ss = int(input('Số giây: '))
print(ss//86400, 'ngày', ss%86400//3600, 'giờ', ss%3600//60, 'phút', ss%60, 'giây')
```

### VD 2 – Tam giác (Heron)
```python
a = float(input('a = '))
b = float(input('b = '))
c = float(input('c = '))
# Giả sử ba cạnh tạo thành tam giác theo đề.
p = (a+b+c)/2
print('Chu vi:', 2*p)
print('Diện tích:', (p*(p-a)*(p-b)*(p-c))**0.5)
```

## Bài 19 – Câu lệnh rẽ nhánh if (tr. 101–104)

### TH 1 – Chẵn lẻ
```python
n = int(input('n = '))
if n % 2 == 0:
    print('Chẵn')
else:
    print('Lẻ')
```

### TH 2 – Tiền điện theo bậc của bài tập
```python
k = float(input('Số kWh: '))
if k < 0:
    print('Không hợp lệ')
elif k <= 50:
    print(k*1678)
elif k <= 100:
    print(50*1678 + (k-50)*1734)
else:
    print(50*1678 + 50*1734 + (k-100)*2014)
# Đơn giá giả định trong SGK, không phải bảng giá hiện hành.
```

### LT 1 – Khoảng giá trị
```python
x, y, z = 5, 3, 8
print(0 < x < 10)
print(y < 1 or y > 2)
print(0 <= z <= 1 or 5 <= z <= 10)
```

### LT 2 – Ví dụ thỏa mãn biểu thức
```python
m, n = 20, 7
print(100 % m == 0 and n % 5 != 0)
m = 100
print(m % 100 == 0 and m % 400 != 0)
n = 8
print(n % 3 == 0 or (n % 3 != 0 and n % 4 == 0))
```

### VD 1 – Tiền mua cam
```python
kg = float(input('Khối lượng: '))
if kg < 0:
    print('Không hợp lệ')
elif kg < 5:
    print(kg*12000)
else:
    print(kg*10000)
```

### VD 2 – Năm nhuận
```python
n = int(input('Năm: '))
if n % 400 == 0 or (n % 4 == 0 and n % 100 != 0):
    print('Năm nhuận')
else:
    print('Không nhuận')
```

## Bài 20 – Câu lệnh lặp for (tr. 105–107)

### TH 1 – Liệt kê ước
```python
n = int(input('n > 0: '))
for i in range(1, n+1):
    if n % i == 0:
        print(i, end=' ')
```

### TH 2 – Đếm ước thực sự
```python
n = int(input('n > 0: '))
dem = 0
for i in range(1, n):
    if n % i == 0:
        dem += 1
print(dem)
```

### LT 1 – Bình phương của tổng
```python
n = int(input('n = '))
s = 0
for k in range(n+1):
    s += k
print(s*s)  # (n(n+1)/2)^2
```

### LT 2 – Giai thừa
```python
n = int(input('n >= 0: '))
p = 1
for k in range(1, n+1):
    p *= k
print(p)
```

### VD 1 – Tổng nghịch đảo
```python
n = int(input('n > 0: '))
s = 0
for k in range(1, n+1):
    s += 1/k
print(s)
```

### VD 2 – Tổng lập phương
```python
n = int(input('n = '))
s = 0
for k in range(1, n+1):
    s += k**3
print(s)
```

## Bài 21 – Câu lệnh lặp while (tr. 108–110)

### TH 1 – In 1 đến 100
```python
k = 1
while k <= 100:
    print(k, end=' ')
    k += 1
```

### TH 2 – Bảng chữ cái
```python
k = 65
while k <= 90:
    print(chr(k), end=' ')
    if (k-64) % 10 == 0:
        print()
    k += 1
print()
```

### LT 1 – Cấp số cộng dưới 100
```python
x = 1
while x + 3 < 100:
    x += 3
print(x)  # 97
```

### LT 2 – Đếm số thỏa điều kiện
```python
# 100 số tự nhiên đầu tiên: 0 đến 99.
k, dem = 0, 0
while k < 100:
    if k % 5 == 0 or k % 3 == 1:
        dem += 1
    k += 1
print(dem)
# Nếu lớp quy ước 1 đến 100: đổi k=1 và k<=100.
```

### VD – Bảng 10 hàng
```python
k = 1
while k <= 100:
    print(f'{k:3}', end=' ')
    if k % 10 == 0:
        print()
    k += 1
```

## Bài 22 – Kiểu dữ liệu danh sách (tr. 111–114)

### TH 1 – Danh sách lớp
```python
n = int(input('Số học sinh: '))
a = []
for i in range(n):
    a.append(input('Tên: '))
for ten in a:
    print(ten)
```

### TH 2 – Tổng và trung bình
```python
n = int(input('Số phần tử: '))
a = []
for i in range(n):
    a.append(int(input('Số: ')))
for x in a:
    print(x, end=' ')
print('\nTổng:', sum(a))
if len(a) > 0:
    print('Trung bình:', sum(a)/len(a))
else:
    print('Danh sách rỗng')
```

### LT 1 – Xóa cuối
```python
a = [1, 2, 3]
if len(a) > 0:
    del a[len(a)-1]
print(a)
```

### LT 2 – Thêm đầu
```python
a = [2, 3]
a = [1] + a
print(a)
```

### VD – Max, min và chỉ số
```python
a = [5, 2, 9, 1, 9]
if a:
    imax = imin = 0
    for i in range(1, len(a)):
        if a[i] > a[imax]:
            imax = i
        if a[i] < a[imin]:
            imin = i
    print('Max:', a[imax], 'chỉ số:', imax)
    print('Min:', a[imin], 'chỉ số:', imin)
# Nếu trùng giá trị, lấy vị trí xuất hiện đầu tiên.
```

## Bài 23 – Một số lệnh làm việc với dữ liệu danh sách (tr. 115–118)

### TH 1 – Đảo thứ tự nhập
```python
n = int(input('Số học sinh: '))
a = []
for i in range(n):
    a.insert(0, input('Tên: '))
for ten in a:
    print(ten)
```

### TH 2 – Bỏ số âm
```python
a = [0, 1, -3, -10, 5, 9, -20, 55]
i = 0
while i < len(a):
    if a[i] < 0:
        a.pop(i)
    else:
        i += 1
print(a)
```

### TH 3 – Tìm mẫu 1, 2, 3
```python
a = [0, 4, 0, 1, 2, 3, 8, 9]
vi_tri = -1
for i in range(len(a)-2):
    if a[i] == 1 and a[i+1] == 2 and a[i+2] == 3:
        vi_tri = i
        break
if vi_tri == -1:
    print('Không tìm thấy')
else:
    print(vi_tri)
```

### LT 1 – Chèn phần tử
```python
a = [1, 2, 2, 3, 4, 5, 5]
a.insert(1, 1)
print(a)
a.insert(6, 3)
a.insert(7, 4)
print(a)
```

### LT 2 – Xóa phần giữa
```python
a = [1, 2, 3, 4, 5, 6]
n = len(a)
if n % 2 == 1:
    del a[n//2]
elif n > 0:
    del a[n//2-1:n//2+1]
print(a)
```

### VD 1 – Dãy số chẵn
```python
n = int(input('n = '))
a = []
for i in range(n):
    a.append(2*i)
print(a)
```

### VD 2 – Fibonacci
```python
n = int(input('n = '))
a = []
x, y = 0, 1
for i in range(n):
    a.append(x)
    x, y = y, x+y
print(a)
```

## Bài 24 – Xâu kí tự (tr. 119–122)

### TH 1 – Nhập và in họ tên
```python
n = int(input('Số học sinh: '))
a = []
for i in range(n):
    a.append(input('Họ tên: '))
for s in a:
    print(s)
```

### TH 2 – Tìm xâu con
```python
s = input('Xâu: ')
print('Có' if '10' in s else 'Không')
# Cách duyệt từng cặp kí tự:
kq = False
for i in range(len(s)-1):
    if s[i] == '1' and s[i+1] == '0':
        kq = True
print(kq)
```

### LT 1 – Ba kí tự đầu
```python
s = input('Xâu: ')
print(s[:3])
```

### LT 2 – Tìm chữ số
```python
s = input('Xâu: ')
co = False
for c in s:
    if '0' <= c <= '9':
        co = True
        break
print('Có chữ số' if co else 'Không có chữ số')
```

### VD 1 – Chèn vào giữa xâu
```python
s1 = input('s1 = ')
s2 = input('s2 = ')
k = len(s2)//2
print(s2[:k] + s1 + s2[k:])
```

### VD 2 – Đếm học sinh tên Hương
```python
n = int(input('Số học sinh: '))
dem = 0
for i in range(n):
    s = input('Họ tên: ').strip()
    if s == 'Hương' or s.endswith(' Hương'):
        dem += 1
print(dem)
# So khớp tên cuối, không đếm nhầm Hương ở họ đệm.
```

## Bài 25 – Một số lệnh làm việc với xâu kí tự (tr. 123–126)

### TH 1 – Tách dãy số
```python
a = []
for s in input('Dãy số nguyên: ').split():
    a.append(int(s))
print('Số lượng:', len(a))
for x in a:
    print(x, end=' ')
```

### TH 2 – Chuẩn hóa dấu cách
```python
s = input('Văn bản: ')
print(' '.join(s.split()))
```

### TH 3 – In hai cột họ tên
```python
n = int(input('Số học sinh: '))
print('Nhập từng họ tên:')
a = []
for i in range(n):
    tu = input().split()
    if tu:
        a.append((tu[-1], ' '.join(tu[:-1])))
print(f'{"Tên":15} Họ đệm')
for ten, hodem in a:
    print(f'{ten:15} {hodem}')
```

### LT 1 – Tổng dãy số thực
```python
s = 0
for x in input('Các số: ').split():
    s += float(x)
print(s)
```

### LT 2 – Tên và họ đệm
```python
s = input('Họ tên: ').split()
if s:
    print('Tên:', s[-1])
    print('Họ đệm:', ' '.join(s[:-1]))
```

### VD 1 – ƯCLN
```python
a, b = map(int, input('Hai số tự nhiên: ').split())
while b != 0:
    a, b = b, a % b
print(a)
```

### VD 2 – Tìm tên trùng
```python
n = int(input('Số học sinh: '))
a = []
for i in range(n):
    s = input('Họ tên: ').split()
    if s:
        a.append(s[-1].lower())
ten = input('Tên cần tìm: ').strip().lower()
print(a.count(ten))
```

## Bài 26 – Hàm trong Python (tr. 127–130)

### TH 1 – Hàm chào hỏi
```python
def meeting():
    ten = input('Họ tên: ')
    print('Xin chào', ten)

meeting()
```

### TH 2 – Kiểm tra số nguyên tố
```python
def prime(n):
    if n < 2:
        return False
    for k in range(2, n):
        if n % k == 0:
            return False
    return True

print(prime(int(input('n = '))))
```

### LT 1 – Các ước nguyên tố
```python
def prime(n):
    if n < 2:
        return False
    for k in range(2, n):
        if n % k == 0:
            return False
    return True

def uoc_nguyen_to(n):
    for k in range(2, n+1):
        if n % k == 0 and prime(k):
            print(k, end=' ')

uoc_nguyen_to(int(input('n > 0: ')))
```

### LT 2 – Hàm numbers
```python
def numbers(s):
    dem = 0
    for c in s:
        if '0' <= c <= '9':
            dem += 1
    return dem

print(numbers(input('Xâu: ')))
```

### VD 1 – Nhiều lệnh return
```python
def prime(n):
    if n < 2:
        return False  # Loại 0, 1 và số âm ngay.
    k = 2
    while k < n:
        if n % k == 0:
            return False  # Dừng ngay khi thấy ước.
        k += 1
    return True  # Đã kiểm tra hết mà không có ước.

# Khác cách đếm ước: không cần duyệt tiếp khi tìm thấy ước.
print(prime(21), prime(23))  # False True
```

### VD 2 – Đếm chữ số và chữ cái tiếng Anh
```python
def numbers(s):
    dem = 0
    for c in s:
        if '0' <= c <= '9':
            dem += 1
    return dem

def letters(s):
    dem = 0
    for c in s:
        if 'a' <= c <= 'z' or 'A' <= c <= 'Z':
            dem += 1
    return dem

s = input('Xâu: ')
print('Chữ số:', numbers(s))
print('Chữ cái tiếng Anh:', letters(s))
```

## Bài 27 – Tham số của hàm (tr. 131–135)

### TH 1 – Hàm f_sum
```python
def f_sum(A, b):
    s = 0
    for x in A:
        if b == 0 or x > 0:
            s += x
    return s

print(f_sum([1, -2, 3], 0))
print(f_sum([1, -2, 3], 1))
```

### TH 2 – Hàm f_dem
```python
def f_dem(msg, sep):
    return len(msg.split(sep))

print(f_dem('Học lập trình Python', ' '))
print(f_dem('Học lập trình Python', '-'))
```

### TH 3 – Gộp xen kẽ hai xâu
```python
def merge_str(s1, s2):
    s = ''
    n = min(len(s1), len(s2))
    for i in range(n):
        s += s1[i] + s2[i]
    return s + s1[n:] + s2[n:]

print(merge_str('1111', '0000'))
print(merge_str('abcde', '12'))
```

### LT 1 – Hàm power
```python
def power(a, b, c):
    return (a+b)**c

print(power(2, 3, 2))
```

### LT 2 – Tổng n số tự nhiên
```python
def tong(A):
    s = 0
    for x in A:
        s += x
    return s

A = list(map(int, input('Nhập các số tự nhiên: ').split()))
print(tong(A))
```

### VD 1 – ƯCLN, BCNN (dấu phẩy)
```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

a, b = map(int, input('a,b = ').split(','))
u = gcd(a, b)
print('ƯCLN:', u)
print('BCNN:', a*b//u if u else 0)
```

### VD 2 – Hàm change
```python
def change(ho_ten, c):
    if c == 0:
        return ho_ten.upper()
    return ho_ten.lower()

print(change(input('Họ tên: '), int(input('c = '))))
```

## Bài 28 – Phạm vi của biến (tr. 136–140)

### TH 1 – Lọc theo ngưỡng
```python
def Select(A, x):
    B = []
    for a in A:
        if a >= x:
            B.append(a)
    return B

print(Select([1, 5, 2, 7], 3))
```

### TH 2 – Tách từ và đổi kiểu chữ
```python
def Tach_tu(Str, c):
    A = Str.split()
    for i in range(len(A)):
        if c == 0:
            A[i] = A[i].upper()
        elif c == 1:
            A[i] = A[i].lower()
        elif c == 2:
            A[i] = A[i].title()
    return A

print(Tach_tu(input('Xâu: '), int(input('c = '))))
```

### TH 3 – Tách số dương và âm
```python
def Nhap_Dulieu():
    return list(map(int, input('Dãy số: ').split()))

def getB(A):
    B = []
    for x in A:
        if x > 0:
            B.append(x)
    return B

def getC(A):
    C = []
    for x in A:
        if x < 0:
            C.append(x)
    return C

A = Nhap_Dulieu()
print('A:', A)
print('B:', getB(A))
print('C:', getC(A))
```

### LT 1 – Lấy kí tự đầu
```python
def lay_ki_tu_dau(sList):
    cList = []
    for s in sList:
        cList.append(s[0] if s else '')
    return cList

print(lay_ki_tu_dau(['An', 'Bình', 'Chi']))
```

### LT 2 – Tách theo chỉ số chẵn và lẻ
```python
def Tach_day(A):
    B, C = [], []
    for i in range(len(A)):
        if i % 2 == 0:
            B.append(A[i])
        else:
            C.append(A[i])
    return B, C

B, C = Tach_day([10, 20, 30, 40, 50])
print(B, C)
```

### VD 1 – Trả về ƯCLN và BCNN
```python
def ucln_bcnn(m, n):
    a, b = abs(m), abs(n)
    while b:
        a, b = b, a % b
    return a, abs(m*n)//a if a else 0

m, n = map(int, input('m n: ').split())
u, b = ucln_bcnn(m, n)
print('ƯCLN:', u, 'BCNN:', b)
```

### VD 2 – Ngày hợp lệ
```python
def nhuan(y):
    return y % 400 == 0 or (y % 4 == 0 and y % 100 != 0)

def hop_le(d, m, y):
    if y < 1 or not 1 <= m <= 12:
        return False
    thang = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    if nhuan(y):
        thang[1] = 29
    return 1 <= d <= thang[m-1]

d, m, y = map(int, input('Ngày tháng năm: ').split())
print('Hợp lệ' if hop_le(d, m, y) else 'Không hợp lệ')
```

## Bài 29 – Nhận biết lỗi chương trình (tr. 141–144)

### TH 1 – Tổng, hiệu, thương và dữ liệu sai
```python
try:
    m, n = map(int, input('m n: ').split())
    print('Tổng:', m+n, 'Hiệu:', m-n)
    print('Thương:', m/n)
except ValueError:
    print('Phải nhập đúng hai số nguyên')
except ZeroDivisionError:
    print('Không chia được cho 0')
# Thử: 8 2; a 2; 8; 8 0.
```

### TH 2 – Nhập danh sách số nguyên
```python
try:
    n = int(input('Số phần tử: '))
    if n < 0:
        print('n không được âm')
    else:
        A = []
        for i in range(n):
            A.append(int(input('Số: ')))
        print(A)
except ValueError:
    print('Dữ liệu phải là số nguyên')
```

### LT 1 – IndexError và TypeError
```python
A = [1, 3, 5, 10, 0]
# for k in range(1, len(A)+1): print(A[k])  # IndexError
for k in range(len(A)):
    print(A[k])
s1, s2 = '101010', 1010101
# s1 + s2  # TypeError: str + int
print(s1 + str(s2))
```

### LT 2 – Trung bình danh sách
```python
# A=[]: ZeroDivisionError. A có phần tử không phải số: TypeError.
# A chưa định nghĩa: NameError.
A = [1, 2, 3]
if A:
    print(sum(A)/len(A))
else:
    print('Không có dữ liệu')
```

### VD 1 – Ước thực sự và kiểm tra đầu vào
```python
try:
    n = int(input('n > 0: '))
    if n <= 0:
        print('n phải dương')
    else:
        A = []
        for k in range(1, n):
            if n % k == 0:
                A.append(k)
        print(A)
except ValueError:
    print('n phải là số nguyên')
# Test: 1 -> []; 12 -> [1, 2, 3, 4, 6]; -1 và abc -> báo sai.
```

### VD 2 – Minh họa NameError
```python
# print(bien_chua_khai_bao)  # Bỏ dấu # để tạo NameError.
bien_chua_khai_bao = 10
print(bien_chua_khai_bao)  # Sau khi sửa.
```

## Bài 30 – Kiểm thử và gỡ lỗi chương trình (tr. 145–148)

### Ví dụ thực hành – ƯCLN bằng phép trừ, theo dõi biến
```python
m = int(input('m > 0: '))
n = int(input('n > 0: '))
if m <= 0 or n <= 0:
    print('Nhập hai số dương')
else:
    k = 0
    while m != n:
        k += 1
        print('Bước', k, ':', m, n)
        if m < n:
            n -= m
        else:
            m -= n
    print('ƯCLN:', m)
# Test: 20,16 -> 4; 5,5 -> 5; 7,3 -> 1.
```

### LT 1 – Chia cho 0
```python
a = float(input('a = '))
b = float(input('b = '))
if b == 0:
    print('Không chia được cho 0')
else:
    print(a/b)
# ZeroDivisionError xảy ra khi mẫu số bằng 0.
```

### LT 2 – Sửa lỗi nối xâu thay vì cộng số
```python
m = int(input('m = '))
n = int(input('n = '))
print(m+n)
# Nếu không dùng int(), 2 và 3 sẽ thành '23' thay vì 5.
```

### VD 1 – Sửa sắp xếp chèn
```python
A = [10, 1, 5, 2, 8, 0, 4]
for i in range(1, len(A)):
    j = i
    while j > 0 and A[j] < A[j-1]:
        A[j], A[j-1] = A[j-1], A[j]
        j -= 1
print(A)
# Phải xét tới phần tử cuối; j > 0 để so được với vị trí 0.
```

### VD 2 – Bộ kiểm thử

Không. Một số test hữu hạn có thể bỏ sót dữ liệu gây lỗi. Cần xét trường hợp biên, dữ liệu sai và các nhánh của chương trình.

```python
def sap_xep(A):
    A = A[:]
    for i in range(1, len(A)):
        j = i
        while j > 0 and A[j] < A[j-1]:
            A[j], A[j-1] = A[j-1], A[j]
            j -= 1
    return A

for A in [[], [1], [3, 2, 1], [1, 2, 3], [2, 2], [-1, 0, -5]]:
    assert sap_xep(A) == sorted(A)
print('Các test đã chọn đều đạt')
```

## Bài 31 – Thực hành viết chương trình đơn giản (tr. 149–152)

### TH 1 – Phân tích thừa số nguyên tố
```python
n = int(input('n > 0: '))
if n < 2:
    print('Không phải số nguyên tố')
else:
    m = n
    k = 2
    NT = []
    while m > 1:
        if m % k == 0:
            NT.append(k)
            m //= k
        else:
            k += 1
    if len(NT) == 1:
        print(n, 'là số nguyên tố')
    else:
        print(n, '=', ' x '.join(map(str, NT)))
```

### TH 2 – Giải phương trình bậc hai
```python
def NhapDL():
    a = float(input('a = '))
    b = float(input('b = '))
    c = float(input('c = '))
    return a, b, c

def GiaiPT1(b, c):
    if b == 0:
        print('Vô số nghiệm' if c == 0 else 'Vô nghiệm')
    else:
        print('x =', -c/b)

def GiaiPT2(a, b, c):
    if a == 0:
        GiaiPT1(b, c)
        return
    delta = b*b - 4*a*c
    if delta < 0:
        print('Vô nghiệm thực')
    elif delta == 0:
        print('Nghiệm kép:', -b/(2*a))
    else:
        print('x1 =', (-b + delta**0.5)/(2*a))
        print('x2 =', (-b - delta**0.5)/(2*a))

a, b, c = NhapDL()
GiaiPT2(a, b, c)
```

### LT 1 – Nhập số thực dương
```python
from math import isfinite
while True:
    try:
        a = float(input('a > 0: '))
        if isfinite(a) and a > 0:
            break
    except ValueError:
        pass
    print('Nhập sai, hãy nhập lại số dương')
print(a)
```

### LT 2 – Hai nhóm bảng cửu chương
```python
for bat_dau in (1, 6):
    for j in range(1, 11):
        for i in range(bat_dau, bat_dau+5):
            print(f'{i:2} x {j:2} = {i*j:3}', end='   ')
        print()
    print()
```

### VD 1 – Đếm năm nhuận
```python
def nhuan(y):
    return y % 400 == 0 or (y % 4 == 0 and y % 100 != 0)

def dem_nhuan(y1, y2):
    dem = 0
    for y in range(y1, y2+1):
        if nhuan(y):
            dem += 1
    return dem

y1, y2 = map(int, input('Y1 Y2: ').split())
print(dem_nhuan(y1, y2))
print('Thế kỉ XXI:', dem_nhuan(2001, 2100))  # 24
```

### VD 2 – Thuật toán Euclid
```python
def UCLN(a, b):
    while b != 0:
        a, b = b, a % b
    return a

a, b = map(int, input('a b: ').split())
print(UCLN(a, b))
```

## Bài 32 – Ôn tập lập trình Python (tr. 153–155)

### TH 1 – Tách họ, đệm, tên
```python
A = input('Họ tên: ').split()
if len(A) >= 2:
    print('Họ:', A[0])
    print('Đệm:', ' '.join(A[1:-1]))
    print('Tên:', A[-1])
elif A:
    print('Tên:', A[0])
else:
    print('Chưa nhập họ tên')
```

### TH 2 – Trọng lượng ở các thiên thể
```python
planet = ['Mặt Trăng', 'Hỏa tinh', 'Kim tinh', 'Mộc tinh', 'Thổ tinh', 'Mặt Trời']
g = [1.62, 3.711, 8.83, 24.79, 10.44, 274.0]
P0 = float(input('Trọng lượng trên Trái Đất (N): '))
for i in range(len(planet)):
    print(i+1, planet[i])
k = int(input('Chọn số thứ tự: '))
if 1 <= k <= len(planet) and P0 >= 0:
    print(planet[k-1], ':', round(P0*g[k-1]/9.8, 3), 'N')
else:
    print('Dữ liệu không hợp lệ')
# Dùng các gia tốc xấp xỉ theo bài tập SGK.
```

### TH 3 – Kiểm tra ngày dạng ngày-tháng-năm
```python
def nhuan(y):
    return y % 400 == 0 or (y % 4 == 0 and y % 100 != 0)

def hop_le(d, m, y):
    if y < 1 or not 1 <= m <= 12:
        return False
    ngay_thang = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    if nhuan(y):
        ngay_thang[1] = 29
    return 1 <= d <= ngay_thang[m-1]

try:
    d, m, y = map(int, input('dd-mm-yyyy: ').split('-'))
    print('Hợp lệ' if hop_le(d, m, y) else 'Không hợp lệ')
except ValueError:
    print('Sai định dạng')
```

### LT – Sắp xếp họ tên đầy đủ
```python
n = int(input('Số học sinh: '))
A = []
for i in range(n):
    A.append(' '.join(input('Họ tên: ').split()))
A.sort(key=str.casefold)
for ten in A:
    print(ten)
# Sắp theo thứ tự mặc định Python, không phân biệt hoa/thường.
# Thứ tự chữ cái và dấu tiếng Việt được xử lý ở VD 2.
```

### VD 1a – Số ngày thành ngày tháng năm
```python
from datetime import date, timedelta
# Quy ước: 01-01-1990 tương ứng n = 0.
moc = date(1990, 1, 1)
n = int(input('Số ngày kể từ mốc: '))
if n >= 0:
    try:
        print((moc + timedelta(days=n)).strftime('%d-%m-%Y'))
    except OverflowError:
        print('Ngoài phạm vi ngày hỗ trợ')
else:
    print('n phải không âm')
```

### VD 1b – Ngày tháng năm thành số ngày
```python
from datetime import date
try:
    d, m, y = map(int, input('dd-mm-yyyy: ').split('-'))
    ngay = date(y, m, d)
    n = (ngay - date(1990, 1, 1)).days
    if n >= 0:
        print(n)
    else:
        print('Ngày trước mốc 01-01-1990')
except ValueError:
    print('Ngày không hợp lệ')
```

### VD 2 – Sắp xếp tên, họ, đệm theo chữ cái tiếng Việt
```python
import unicodedata

# Thứ tự chữ cơ sở; dấu thanh: ngang, huyền, hỏi, ngã, sắc, nặng.
bang = ['aàảãáạ', 'ăằẳẵắặ', 'âầẩẫấậ', 'b', 'c', 'd', 'đ',
        'eèẻẽéẹ', 'êềểễếệ', 'f', 'g', 'h', 'iìỉĩíị', 'j', 'k', 'l',
        'm', 'n', 'oòỏõóọ', 'ôồổỗốộ', 'ơờởỡớợ', 'p', 'q', 'r', 's',
        't', 'uùủũúụ', 'ưừửữứự', 'v', 'w', 'x', 'yỳỷỹýỵ', 'z']
thu_tu = {}
for i, nhom in enumerate(bang):
    for j, c in enumerate(nhom):
        thu_tu[c] = (i, j)

def khoa_chu(s):
    s = unicodedata.normalize('NFC', s.lower())
    # So theo chữ cơ sở và dấu như thứ tự từng kí tự của bài.
    return tuple(thu_tu.get(c, (-1, 0) if c == ' ' else (len(bang), ord(c))) for c in s)

def khoa_hoten(s):
    A = s.split()
    ten = A[-1] if A else ''
    ho = A[0] if len(A) >= 2 else ''
    dem = ' '.join(A[1:-1])
    return khoa_chu(ten), khoa_chu(ho), khoa_chu(dem)

n = int(input('Số học sinh: '))
A = []
for i in range(n):
    A.append(' '.join(input('Họ tên: ').split()))
A.sort(key=khoa_hoten)
for ten in A:
    print(ten)
```

### VD 3 – Tìm ước nguyên tố nhỏ nhất, tối ưu căn bậc hai
```python
def uoc_nt_nho_nhat(n):
    if n < 2:
        return None
    k = 2
    while k*k <= n:
        if n % k == 0:
            return k
        k += 1
    return n

n = int(input('n = '))
k = uoc_nt_nho_nhat(n)
if k is None:
    print('Không có ước nguyên tố')
elif k == n:
    print(n, 'là số nguyên tố')
else:
    print('Ước nguyên tố nhỏ nhất:', k)
```

### Bổ sung cho VD 3 – Phân tích thừa số tối ưu
```python
def phan_tich(n):
    A = []
    k = 2
    while k*k <= n:
        while n % k == 0:
            A.append(k)
            n //= k
        k += 1
    if n > 1:
        A.append(n)
    return A

n = int(input('n > 1: '))
if n > 1:
    print(n, '=', ' x '.join(map(str, phan_tich(n))))
else:
    print('Không có thừa số nguyên tố')
```

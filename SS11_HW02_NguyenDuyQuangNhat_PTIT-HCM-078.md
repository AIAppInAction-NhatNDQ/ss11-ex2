Bai 2: Toi Uu Prompt Sinh Docstring & Giai Thich Logic

1. Phan tich lo hong cua prompt cu: "Giai thich ham nay lam gi va them comment vao code giup toi: [Doan code]"

- Thieu Vai tro: Khong dinh huong AI la chuyen gia gi (Java Developer? Business Analyst?). AI khong biet can giai thich o muc do nao.
- Thieu Ngu canh: Khong cung cap boi canh du an (E-commerce, tinh chiet khau, ...). AI giai thich chung chung, khong dung tu ngu nghiep vu.
- Thieu Rang buoc cu the: Khong yeu cau AI map bien a, b, c thanh ten co nghia. Khong yeu cau dinh dang Javadoc chuan. Khong yeu cau comment inline.
- Thieu Dinh dang: Khong quy dinh output la code block, khong quy dinh co giu nguyen logic cu hay khong.
- Ket qua: AI tra ve loi giai thich chung chung, khong map duoc bien voi nghiep vu thuc te, khong dung Javadoc, khong dung duoc cho viec bao tri sau nay.

2. Prompt toi uu moi:

```
Dong vai Senior Java Developer tai du an thuong mai dien tu TechShop.

Muc tieu: Phan tich doan code tinh chiet khau duoi day va thuc hien cac cong viec sau:
1. Dich nguoc (reverse-engineer) logic code, giai thich y nghia nghiep vu cua tung bien.
2. Dat ten lai cho cac bien a, b, c thanh ten co y nghia. Biet rang: b=1 la loai khach hang Silver, b=2 la loai khach hang Gold, c la voucher mien phi ship (freeship).
3. Them Javadoc chuan cho ham va comment inline cho cac dong code phuc tap.

Ngu canh: Day la ham tinh toan gia tri chiet khau cho don hang trong he thong E-commerce. Code hien tai dang duoc viet boi developer cu va hoan toan khong co comment.

Rang buoc:
- Giu nguyen logic xu ly ban dau, khong thay doi thuat toan.
- Su dung Javadoc chuan Java.
- Cac bien phai duoc dat lai theo nghiep vu thuc te.
- Comment inline chi viet cho cac dong logic phuc tap, khong viet comment cho cac dong hien nhien.

Dinh dang: Chi tra ve ma nguon Java da duoc refactor trong mot code block, kem Javadoc va comment day du.

Doan code can xu ly:
public double cD(double a, int b, double c) {
    double result = a;
    if (b == 1) {
        result = a * 0.95;
    } else if (b == 2) {
        result = a * 0.90;
    }
    if (a >= 1000000 && c > 0) {
        result = result + c;
    }
    if (result > a) {
        result = a;
    }
    return result;
}
```

3. Ket qua ma nguon do AI sinh ra:

```java
/**
 * Tinh toan gia tri chiet khau cho don hang dua tren loai khach hang
 * va cac dieu kien khuyen mai.
 *
 * @param orderAmount   Tong gia tri don hang truoc chiet khau
 * @param customerType  Loai khach hang: 1 - Silver, 2 - Gold
 * @param freeshipVoucher Gia tri voucher mien phi ship
 * @return Gia tri don hang sau khi ap dung chiet khau
 */
public double calculateDiscount(double orderAmount, int customerType, double freeshipVoucher) {
    double result = orderAmount;

    // Ap dung chiet khau theo loai khach hang
    if (customerType == 1) { // Khach hang Silver duoc giam 5%
        result = orderAmount * 0.95;
    } else if (customerType == 2) { // Khach hang Gold duoc giam 10%
        result = orderAmount * 0.90;
    }

    // Neu don hang tu 1.000.000 VND tro len va co voucher freeship,
    // thi duoc cong them gia tri voucher vao hoa don (khuyen mai ship)
    if (orderAmount >= 1000000 && freeshipVoucher > 0) {
        result = result + freeshipVoucher;
    }

    // Dam bao gia tri chiet khau khong vuot qua gia tri don hang ban dau
    if (result > orderAmount) {
        result = orderAmount;
    }

    return result;
}
```

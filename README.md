# annguyen-xuan24810310247

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 100

// Cau 1: Dinh nghia cau truc ngay
typedef struct {
    int ngay;
    int thang;
    int nam;
} Ngay;

// Cau 1: Dinh nghia cau truc hang hoa
typedef struct {
    char maHang[20];
    char tenHang[50];
    Ngay ngayXuat;
    float giaXuat;
} HangHoa;

// Cau 2: Nhap mang n hang hoa
void nhapMang(HangHoa a[], int n) {
    for (int i = 0; i < n; i++) {
        printf("\nNhap hang hoa thu %d:\n", i + 1);

        printf("Ma hang: ");
        scanf("%s", a[i].maHang);

        getchar(); // Xoa ky tu Enter

        printf("Ten hang: ");
        fgets(a[i].tenHang, sizeof(a[i].tenHang), stdin);

        // Xoa ky tu xuong dong trong ten
        a[i].tenHang[strcspn(a[i].tenHang, "\n")] = '\0';

        printf("Ngay xuat (dd mm yyyy): ");
        scanf("%d%d%d",
              &a[i].ngayXuat.ngay,
              &a[i].ngayXuat.thang,
              &a[i].ngayXuat.nam);

        printf("Gia xuat (trieu dong): ");
        scanf("%f", &a[i].giaXuat);
    }
}

// Cau 3: Xuat mang n hang hoa
void xuatMang(HangHoa a[], int n) {
    printf("\n%-15s %-25s %-15s %-15s\n",
           "Ma hang", "Ten hang", "Ngay xuat", "Gia (trieu)");

    for (int i = 0; i < n; i++) {
        printf("%-15s %-25s %02d/%02d/%04d %-15.2f\n",
               a[i].maHang,
               a[i].tenHang,
               a[i].ngayXuat.ngay,
               a[i].ngayXuat.thang,
               a[i].ngayXuat.nam,
               a[i].giaXuat);
    }
}

// Ham doi cho 2 hang hoa
void hoanDoi(HangHoa *a, HangHoa *b) {
    HangHoa temp = *a;
    *a = *b;
    *b = temp;
}

// Cau 4: Quick Sort tang dan theo gia xuat
void quickSort(HangHoa a[], int left, int right) {
    int i = left;
    int j = right;
    float pivot = a[(left + right) / 2].giaXuat;

    while (i <= j) {
        while (a[i].giaXuat < pivot)
            i++;

        while (a[j].giaXuat > pivot)
            j--;

        if (i <= j) {
            hoanDoi(&a[i], &a[j]);
            i++;
            j--;
        }
    }

    if (left < j)
        quickSort(a, left, j);

    if (i < right)
        quickSort(a, i, right);
}

// Cau 5: Tim kiem nhi phan hang hoa co gia bang X
void timKiemNhiPhan(HangHoa a[], int n, float X) {
    int left = 0;
    int right = n - 1;
    int mid;
    int found = -1;

    // Tim mot vi tri co gia bang X
    while (left <= right) {
        mid = (left + right) / 2;

        if (a[mid].giaXuat == X) {
            found = mid;
            break;
        }
        else if (a[mid].giaXuat < X) {
            left = mid + 1;
        }
        else {
            right = mid - 1;
        }
    }

    if (found == -1) {
        printf("\nKhong tim thay hang hoa co gia %.2f trieu dong.\n", X);
        return;
    }

    // Tim vi tri dau tien co gia bang X
    int first = found;
    while (first > 0 && a[first - 1].giaXuat == X) {
        first--;
    }

    // Tim vi tri cuoi cung co gia bang X
    int last = found;
    while (last < n - 1 && a[last + 1].giaXuat == X) {
        last++;
    }

    printf("\nCac hang hoa co gia xuat bang %.2f trieu dong:\n", X);

    xuatMang(a + first, last - first + 1);
}

// Cau 6: Ham main
int main() {
    HangHoa a[MAX];
    int n;
    float X;

    // Nhap so luong hang hoa
    do {
        printf("Nhap so luong hang hoa n (1-%d): ", MAX);
        scanf("%d", &n);
    } while (n < 1 || n > MAX);

    // Nhap mang
    nhapMang(a, n);

    // Hien thi mang vua nhap
    printf("\n========== DANH SACH HANG HOA VUA NHAP ==========\n");
    xuatMang(a, n);

    // Sap xep Quick Sort
    quickSort(a, 0, n - 1);

    printf("\n========== DANH SACH SAU KHI SAP XEP ==========\n");
    xuatMang(a, n);

    // Nhap gia X can tim
    printf("\nNhap gia X can tim (trieu dong): ");
    scanf("%f", &X);

    // Tim kiem nhi phan
    timKiemNhiPhan(a, n, X);

    return 0;
}

# 912. Sort an Array

## Input / Output
- Input: Mảng số nguyên `nums`, độ dài từ 1 đến 50.000 (`1 <= nums.length <= 5 * 10^4`), mỗi phần tử trong khoảng từ -50.000 đến 50.000 (`-5 * 10^4 <= nums[i] <= 5 * 10^4`), có thể âm, bằng 0 hoặc trùng nhau.
- Output: Mảng `nums` đã sắp xếp theo thứ tự tăng dần.
- Yêu cầu: Không dùng hàm sort có sẵn, độ phức tạp thời gian khoảng O(n log n) và ít tốn bộ nhớ phụ nhất có thể.

## Giải thuật
Tên thuật toán: Heap Sort.

Nguyên lý:
- Xây dựng max heap từ mảng ban đầu để số lớn nhất nằm ở đầu (index 0).
- Đổi phần tử lớn nhất ở đầu với phần tử cuối của đoạn đang xét.
- Thu gọn phần heap lại, gọi heapify để chỉnh lại cho đúng max heap rồi lặp lại cho tới khi sắp xếp xong.
- Độ phức tạp thời gian O(n log n), không gian phụ O(1).

## Mã giả
HeapSort(a, n):
    // Tạo max heap từ dưới lên
    i chạy từ n/2 - 1 về 0:
        Heapify(a, n, i)

    // Đưa số lớn nhất về cuối rồi thu gọn heap
    i chạy từ n - 1 về 1:
        đổi chỗ a[0] và a[i]
        Heapify(a, i, 0)

Heapify(a, n, i):
    largest = i
    left = 2*i + 1
    right = 2*i + 2

    nếu left < n và a[left] > a[largest] -> largest = left
    nếu right < n và a[right] > a[largest] -> largest = right

    nếu largest != i:
        đổi chỗ a[i] và a[largest]
        Heapify(a, n, largest)

## Demo
Mảng ban đầu: [5, 1, 1, 2, 0, 0] (6 phần tử)

Tạo max heap ban đầu:
- Xét index 2 (giá trị 1), con trái 0 (index 5) -> giữ nguyên [5, 1, 1, 2, 0, 0]
- Xét index 1 (giá trị 1), con trái 2 (index 3), con phải 0 (index 4) -> đổi 1 với 2 -> [5, 2, 1, 1, 0, 0]
- Xét gốc index 0 (giá trị 5), con trái 2, con phải 1 -> giữ nguyên -> Max heap: [5, 2, 1, 1, 0, 0]

Đưa số lớn nhất về cuối và heapify:
- Đổi 5 với cuối (0) -> [0, 2, 1, 1, 0 | 5] -> heapify 5 số đầu -> [2, 1, 1, 0, 0 | 5]
- Đổi 2 với cuối đoạn đang xét (0) -> [0, 1, 1, 0 | 2, 5] -> heapify 4 số đầu -> [1, 0, 1, 0 | 2, 5]
- Đổi 1 với cuối đoạn đang xét (0) -> [0, 0, 1 | 1, 2, 5] -> heapify 3 số đầu -> [1, 0, 0 | 1, 2, 5]
- Đổi 1 với cuối đoạn đang xét (0) -> [0, 0 | 1, 1, 2, 5] -> heapify 2 số đầu -> [0, 0 | 1, 1, 2, 5]
- Đổi 0 với 0 -> [0 | 0, 1, 1, 2, 5]

Mảng sau khi sắp xếp: [0, 0, 1, 1, 2, 5]

## Chương trình C#
```csharp
using System;

public class Solution
{
    public int[] SortArray(int[] nums)
    {
        int n = nums.Length;

        for (int i = n / 2 - 1; i >= 0; i--)
        {
            Heapify(nums, n, i);
        }

        for (int i = n - 1; i > 0; i--)
        {
            int tmp = nums[0];
            nums[0] = nums[i];
            nums[i] = tmp;

            Heapify(nums, i, 0);
        }
        return nums;
    }

    private void Heapify(int[] a, int n, int i)
    {
        int largest = i;
        int l = 2 * i + 1;
        int r = 2 * i + 2;

        if (l < n && a[l] > a[largest]) largest = l;
        if (r < n && a[r] > a[largest]) largest = r;

        if (largest != i)
        {
            int tmp = a[i];
            a[i] = a[largest];
            a[largest] = tmp;

            Heapify(a, n, largest);
        }
    }
}

class Program
{
    static void Main()
    {
        Solution sol = new Solution();
        int[] nums = { 5, 1, 1, 2, 0, 0 };
        sol.SortArray(nums);
        Console.WriteLine(string.Join(", ", nums));
    }
}
---
title: 'C++各种奇怪功能'
date: 2026-11-09T11:40:15+08:00
draft: false
math: true
author: "Jsxts"
description: ""
summary: ""
tags: []
categories: []
showToc: true
TocOpen: false
hidemeta: false
comments: false
---

程设课上的新知识。

## BMP 文件读取、编辑与输出

```c++
#include <bits/sdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5;
const int inf = 1e9;
const ll INF = 1e18;
ll read() {
    ll s = 0,f = 1;char ch = getchar();
    while (!isdigit(ch)) f = ch == '-'? -1 : 1, ch = getchar();
    while(isdigit(ch)) s = s * 10 + ch - '0', ch = getchar();
    return s * f;
}
#pragma pack(push, 1)
typedef struct {
    uint16_t signature;      // "BM" (0x4D42)
    uint32_t file_size;      // 文件总大小
    uint16_t reserved1;      // 保留
    uint16_t reserved2;      // 保留
    uint32_t data_offset;    // 图像数据起始偏移
} BMPFileHeader;

typedef struct {
    uint32_t biSize;         // 本结构大小(40字节)
    int32_t biWidth;         // 图像宽度（像素）
    int32_t biHeight;        // 图像高度（像素，正数表示倒序）
    uint16_t biPlanes;       // 颜色平面数（必须为1）
    uint16_t biBitCount;     // 每像素位数
    uint32_t biCompression;  // 压缩类型
    uint32_t biSizeImage;    // 图像数据大小（字节）
    int32_t biXPelsPerMeter; // 水平分辨率（像素/米）
    int32_t biYPelsPerMeter; // 垂直分辨率（像素/米）
    uint32_t biClrUsed;      // 实际使用的颜色数
    uint32_t biClrImportant; // 重要颜色数
} BMPInfoHeader;
#pragma pack(pop)
double dis(int x,int y,int x2,int y2) {
    return sqrt(1.0 * (x - x2) * (x - x2) + 1.0 * (y - y2) * (y - y2));
}
double dis2(int x,int y,int k) {
    double t = sqrt(1.0 * k * k + 1);
    return fabs(k * x - y) / t;
}
int main() {
    // freopen("input.csv","r",stdin);
    // freopen("output.bmp","w",stdout);
    ifstream in("image5.bmp",std::ios::binary);
    BMPFileHeader file;
    BMPInfoHeader info;
    in.read(reinterpret_cast<char*>(&file),sizeof(file));
    in.read(reinterpret_cast<char*>(&info),sizeof(info));
    in.seekg(file.data_offset,ios::beg);
    int w = info.biWidth,h = info.biHeight,sz = file.file_size - file.data_offset;
    vector<uint8_t> vc(sz);
    in.read(reinterpret_cast<char*>(vc.data()),sz);
    //vc里面存了一个w*h*大小的图像数据
    ofstream out("output.bmp",ios::binary);
    out.write(reinterpret_cast<char*>(&file),sizeof(file));
    out.write(reinterpret_cast<char*>(&info),sizeof(info));
    out.write(reinterpret_cast<char*>(vc.data()),sz);
    return 0;
}
```

在两个头之后的是像素数据，每一个像素有三字节的数据，分别是 BGR 的大小。输出就原顺序输出即可。

## .wav 文件的读取、编辑与输出

```c++
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5;
const int inf = 1e9;
const ll INF = 1e18;
ll read() {
    ll s = 0,f = 1;char ch = getchar();
    while (!isdigit(ch)) f = ch == '-'? -1 : 1, ch = getchar();
    while(isdigit(ch)) s = s * 10 + ch - '0', ch = getchar();
    return s * f;
}
struct WAVHeader {
    char riff[4];        // "RIFF"
    uint32_t size;       // file size - 8
    char wave[4];        // "WAVE"
    char fmt[4];         // "fmt "
    uint32_t fmt_size;   // 16
    uint16_t audio_fmt;  // 1 (PCM)
    uint16_t channels;   // 1
    uint32_t sample_rate;
    uint32_t byte_rate;
    uint16_t block_align;
    uint16_t bits_per_sample; // 16
    char data[4];        // "data"
    uint32_t data_size;  // following data bytes
};
int main() {
    WAVHeader file;
    ifstream in("input.wav",ios::binary);
    in.read(reinterpret_cast<char*>(&file),sizeof(file));
    int n;
    std::vector<int16_t> buffer(file.data_size / sizeof(int16_t));
    in.read(reinterpret_cast<char*>(buffer.data()), file.data_size);
    n = buffer.size();
    //buffer里面存储了采样数据
    file.data_size = ans.size() * 2;
    file.size = file.data_size + 36;
    ofstream out("output.wav",ios::binary);
    out.write(reinterpret_cast<char*>(&file),sizeof(file));
    out.write(reinterpret_cast<char*>(ans.data()), ans.size() * 2);
    return 0;
```

## sizeof

` sizeof(type)` 的用法：

- `sizeof(int)`：获取基本数据类型的大小（字节数），`char,bool` 为 $1$，`short` 为 $2$，`int,float` 为 $4$，`long long,double,long double(windows),int*(各种指针)` 为 $8$。

- `sizeof(arr)`：获取数组占用的总字节数（相当于元素个数乘以每个元素的大小），`sizeof(arr[0])`就是获取一个元素的字节数。注意：当数组作为一个变量传进函数里面的时候，调用 `sizeof(arr)` 本质上是求一个指针的大小，所以结果为 $8$ 而不是数组的真实大小。

- `sizeof(node)`：获取一个结构体的大小。

- `sizeof(string)`：获取一个字符串的长度 $+1$（因为最后一个字符是 `\0`）。

## 指针

基础语法：

- 声明指针：`类型* 指针名`。

- 取地址符 `&`：获取变量的内存地址。

- 解引用符 `*`：访问指针指向的内存里的数据。

`int* p = &a`：定义了一个指针 p，p 保存了 a 的内存地址。通过 `*p=...` 可以修改 a 的值。

指针与数组：

- 指针指向一个数组时，一般会退化为指向数组的首元素的指针。即：`int* p=arr` 等价于 `int* p=&arr[0]` 。

- 指针指向数组之后，可以直接用 `p[x]` 调用数组里面的元素，`p[2]` 等价于 `*(p+2)`。

- 专门指向数组的指针：`int (*p)[30]`，事实上与二维数组类似，其指向二维数组的某一行，如 `int arr[2][30];p=&arr[0]` 就是相当于这个指针指向数组 `arr` ，`p[i][j]` 或 `(*(p+i))[j]` 即可调用里面的值。

多级指针：

- 可以用指针指向指针。`int **pp = &p`，pp 为二维数组， `**pp` 即指向 a 的值。

函数指针：

- `int (*funcPtr)(int, int) = function_name`：定义一个指针指向一个函数，`int,int` 为这个函数的参数，这个指针可以作为函数的参数，也可以当成函数直接调用（语法糖）。
- 注意另一种写法 `int *funcPtr(int, int)`，这本质上只是声明一个函数，而这个函数的返回值为 `int*`。

指针与动态内存管理：

- `int *p = new int(10);` 这句代码讲的是用 new 定义了一个动态 `int` 内存，赋值为 $10$，并把其地址赋给 $p$。

- `int *p = new int[10];`，这句代码讲的是用 new 定义了一个动态的内存，并返回一个指针赋值给 p。删除动态内存的时候用 `delete[] p`。

- `int **p = new int*[10];`，这句代码讲的是用 new 定义了一个指向一个“有 $10$ 个元素，每个元素是一个指针"中第 $0$ 个元素的指针，并赋值给 p。显然，这每个元素还没有被分配内存，因此要接着对每个元素分配内存：`p[i]=new int [30]`，这样就得到了一个 $10\times 30$ 的数组。删除动态内存的时候要先把 p 中每个元素的内存删掉，再删掉 p，即先 `delete[] p[i]`，再 `delete[] p`。new 和 delete 的搭配满足 `new[]` 必须搭配 `delete[]`。

## 字符串 str 函数

注意 char 数组不能直接用等于号把一个数组赋值给另一个数组！！！！！！！

### strcpy

`strcpy(a,b)`，把整个 b 复制到 a 中。

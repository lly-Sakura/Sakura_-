
最优二叉树也叫作哈夫曼树(Huffman Tree)
指的是在所有带权二叉树中，带权路径长度(WPL)最小的二叉树

**理解：让权值大的结点尽可能靠近根结点，让权值小的结点尽可能远离根结点，从而使总带权路径长度最小。**

不同带权路径长度的二叉树：
![](assets/e0d2299ab2d8f8af600191ee56321fe8.jpg)

权值(Weight)：
	每个叶子结点都有一个权值，表示该结点的重要程度或者出现频率。


| 结点  | A   | B   | C   | D   |
| --- | --- | --- | --- | --- |
| 权值  | 2   | 3   | 4   | 7   |


路径长度(Path Length) ： 从根结点到某个结点经过的边数。
例如：

![](assets/树_4%201.jpg)
A到A：路径长度为0。
A到B：路径长度为1。
A到D：路径长度为3。

**带权路径长度(WPL)：**
	**每个叶子结点的权值乘以它到根结点的路径长度，然后全部相加。**

公式：

$$
\begin{aligned}
WPL=\sum_{i=1}^n w_{i}l_{i}  \\
w_{i} \text{:第i个叶子结点的权值} \\
l_{i}  \text{:第i个叶子结点到根结点的路径长度} \\
n \text{:叶子结点总数}
\end{aligned}
$$


**如何构造最优二叉树：**
	**使用哈夫曼算法。**

核心思想：

	1.找出所有权值中最小的两个结点。
	2.将这两个结点合并，生成一个新的父结点。
	3.新父结点的权值等于两个子结点权值之和。
	4.删除原来的两个结点，将新结点加入。
	5.重复以上步骤，直到只剩下一个结点。

![](assets/5a4cf0ab7f31b990070c90af7465c9a1_720%201.jpg)

构造最优二叉树代码：

定义结构：
```
//构造最优二叉树
//定义结构
typedef struct node {
	char ch; //结点表示的字符，对于非叶子结点，此数据域不可用。
	int weight; //结点的权值
	int parent; //结点的父结点的下标，为0时表示无父结点
	int lichild, rchild;  //结点的左孩子、右孩子结点的下标，为0时表示无孩子结点
}HuffmanTree[2*MAXLEAFNUM]; //HuffmanTree是一个结构体数组类型
typedef char* HuffmanCode[MAXLEAFNUM+1]; //是一个字符指针数组
```

HuffmanTree一个结构体数组类型

	如：HuffmanTree HT;
	相当于创建了一个能够存储多个哈夫曼结点的数组

数组长度是2 * MAXLEAFNUM :

	哈夫曼树有一个性质：m=2n-1
	n:叶子结点的数量
	m：总结点的数量

假设有4个叶子结点： m = 2 * 4 - 1 = 7

数组的下标 ： 1，2，3，4，5，6，7

前四个是叶子结点 ，后3个是合并产生的非叶子结点。

HuffmanCode的作用：一个字符指针数组

	如：HuffmanCode HC;
	理解为：
	HC[1] = "110";
	HC[2] = "111";
	HC[3] = "10";
	HC[4] = "0";

	每个HC[i]存储一个叶子结点对应的哈夫曼编码
	使用MAXLEAFNUM+1 采用从下标1开始的存储方式

创建最优二叉树：
```
//创建最优二叉树
void createHTree(HuffmanTree HT, char* c, int* w, int n) {
	//数组c[0...n-1]和w[0..n-1]存放n个字符及其概率，构造哈夫曼树HT
	int i, s1, s2;
	if (n <= 1) return; //n小于等于1时，返回
	for (i = 1;i <= n;i++) { //根据n个权值构造n棵只有根节点的二叉树
		HT[i].ch = c[i - 1];
		HT[i].weight = w[i - 1];
		HT[i].parent = HT[i].lichild = HT[i].rchild = 0; //构造根结点，且无孩子
	}
	for (;i < 2 * n;++i) { //初始化
		HT[i].parent = 0;
		HT[i].lichild = 0;
		HT[i].rchild = 0;
	}
	for (i = n + 1;i < 2 * n;i++) {
		//从HT[1...n+1]中选择parent为0且weight（权值）最小的两棵树，其中序号为s1,s2
		select(HT, i - 1, &s1, &s2);
		HT[s1].parent = i;
		HT[s2].parent = i;
		HT[i].lichild = s1;
		HT[i].rchild = s2;
		HT[i].weight = HT[s1].weight + HT[s2].weight;
	}//for
}//createHTree
```

核心：从数组中找出权值最小的两个双亲结点

	循环扫描数组，找出两个父结点的下标，父结点的双亲下标等于0且权值最小的结点。
	1.循环扫描数组
	2.判断parent==0，筛选未合并结点
	3.比较当前结点权值和最小值min1
	4.如果更小，原来的最小值变成第二小
	5.否则，判断是否比第二小值更小
	6.最终得到两个结点的下标s1和s2
	
```
void select(node HT[], int n, int* s1, int* s2) {
	//可以用INT_MAX实现
	int min1 = 999999;
	int min2 = 999999;

	*s1 = 0;
	*s2 = 0;
	for (int i = 1;i <= n;i++) {
		//只选择还没有双亲的结点
		if (HT[i].parent == 0) { //当前结点还没有被合并到其他结点中(当前结点的双亲下标为0的结点），可以去参与下一次权值比较
			if (HT[i].weight < min1) { //比较权值
				//原来的最小值变成第二小
				min2 = min1;
				*s2 = *s1;

				//更新最小值
				min1 = HT[i].weight; //将权值赋给min1
				*s1 = i; //保存最小值的下标
			}
			else if (HT[i].weight < min2) //与min2做比较
			{
				min2 = HT[i].weight; //将权值赋给min2
				*s2 = i; //保存下标p
			}//if
		}//if
	}//for
}//select
```




**哈夫曼树的重要性质：**
	1.哈夫曼树只有叶子结点存储原始权值。
	2.每次选择权值最小的两个结点合并。
	3.每次合并产生一个新父结点，其权值为两个子结点权值之和。
	4.有n个叶子结点的哈夫曼树，一共有2n-1个结点。
	5.有n个叶子结点的哈夫曼树，一共有n-1个非叶子结点。
	6.哈夫曼树是带权路径长度最小的二叉树。


**哈夫曼编码(Huffman Coding)** : 若对每个字符编制相同长度的二进制码，则称为等长编码。通信的接收与发送

通常规定：左分支为0，右分支为1。

![](assets/42f0af22f7c769ec64ef18caddcef9f8_720.jpg)

根据上图：
人们为了提高通信效率，将缩短二进制码的长度，对每个字符设计不同的长度，让电文中出现次数较多的字符采用尽可能短的编码，那么传送的电文码串总长度则可减少。

译码时从树根开始，若译码序列中当前编码为0，则进入当前结点的左子树；为1就进入右子树，到达叶子结点时一个字符就翻译出来了，然后再从树根开始重复上述过程，直到编码序列结束。

例如：101110000100翻译出来是edaac。（按照上图的前缀编码二叉树序列来翻译）

逆向寻炸叶子结点编码：
```
/根据给定的哈夫曼树，从每个叶子结点出发追溯到树根，逆向找出最优二叉树中叶子结点的编码
void HuffmanCoding(HuffmanTree HT, HuffmanCode HC, int n) {
	//n个叶子结点在哈夫曼树HT中的下标为1~n，第i(1<=i<=n)个叶子的编码存放HC[i]中
	char* cd;
	int i, start, c, f;
	if (n <= 1) return;
	cd = (char*)malloc(n * sizeof(char)); 
	cd[n - 1] = '\0';

	for (i = 1;i <= n;i++) {
		start = n - 1;
		for (c = i, f = HT[i].parent;f != 0;c = f, f = HT[f].parent) {
			if (HT[f].lichild == c) { //当前孩子是不是父结点的左孩子
				cd[--start] = '0'; //是 设定左孩子为0
			}
			else
			{
				cd[--start] = '1'; //不是，设定右孩子为1
			}
		}//for
		//为当前叶子结点的编码申请空间
		HC[i] = (char*)malloc((n - start) * sizeof(char));
		strcpy_s(HC[i],n-start, &cd[start]); //找到根结点，编码全部生成后，再申请内存并复制字符串
	}//for
	free(cd); //释放临时空间
}//HuffmanCoding
```

根据上图的 b 叶子结点 ，逆向寻找的过程是 0.30 → 0.55 → 1.00(根结点) 结束 ，按照左分支0，右分支1，逆向寻找的编码临时得到10，正确输出的编码是01。


利用哈夫曼树译码的过程：

	从根结点出发，按照二进制位串中的0和1确定是进入左分支还是右分支，当到达叶子结点时译出一个字符，若位串未结束，则回到根结点继续上述过程，直到位串结束。

```
//用最优二叉树进行译码
//非法编码检查
void Decoding(HuffmanTree HT, int n,const char* buff) {
	//利用具有n个叶子结点的二叉树（存储在数组HT中）进行译码，叶子的下标为1~n
	//buff指向二进制位串编码序列
	int root = 2 * n - 1; //根结点 哈夫曼树总结点数
	int p = root;
	while (*buff) {
		if ((*buff) == '0') { //读取编码
			p = HT[p].lichild; //进入左分支
		}
		else if((*buff)=='1')
		{
			p = HT[p].rchild; //进入右分支
		}
		else
		{
			std::cout << "编码不合法1";
			return;
		}
		if (p == 0) {
			cout << "编码不合法！";
			return;
		}
		if (HT[p].lichild == 0 && HT[p].rchild == 0) { //到达叶子结点
			std::cout << HT[p].ch; //输出字符并返回根结点
			p =root; //回到树根
		} //if
		buff++;
	}//while++
	if (p != root) {
		std::cout << "\n编码不完整！";
	}
}//Decoding
```


完整代码演示：
头文件：
```
#ifndef _HUFFMANTREE_H_
#define _HUFFMANTREE_H_
#define MAXLEAFNUM 50

#include<iostream>
#include<stdio.h>
#include<stdlib.h>
#include<algorithm>
#include<vector>
#include<climits>
#include<string>
using namespace std;

//构造最优二叉树
//定义结构
typedef struct node {
	char ch; //结点表示的字符，对于非叶子结点，此数据域不可用。
	int weight; //结点的权值
	int parent; //结点的父结点的下标，为0时表示无父结点
	int lichild, rchild;  //结点的左孩子、右孩子结点的下标，为0时表示无孩子结点
}HuffmanTree[2*MAXLEAFNUM]; //HuffmanTree是一个结构体数组类型
typedef char* HuffmanCode[MAXLEAFNUM+1]; //是一个字符指针数组

void select(HuffmanTree HT, int n, int* s1, int* s2);
void createHTree(HuffmanTree HT, char* c, int* w, int n);
void HuffmanCoding(HuffmanTree HT, HuffmanCode HC, int n);
void Decoding(HuffmanTree HT, int n,const char* buff);

#endif // !_HUFFMANTREE_H_
```

HuffmanTree.cpp:
```
#include "HuffmanTree.h"

void select(HuffmanTree HT, int n, int* s1, int* s2) {
	//可以用INT_MAX实现
	int min1 = 999999;
	int min2 = 999999;

	*s1 = 0;
	*s2 = 0;
	for (int i = 1;i <= n;i++) {
		//只选择还没有双亲的结点
		if (HT[i].parent == 0) { //当前结点还没有被合并到其他结点中(当前结点的双亲下标为0的结点），可以去参与下一次权值比较
			if (HT[i].weight < min1) { //比较权值
				//原来的最小值变成第二小
				min2 = min1;
				*s2 = *s1;

				//更新最小值
				min1 = HT[i].weight; //将权值赋给min1
				*s1 = i; //保存最小值的下标
			}
			else if (HT[i].weight < min2) //与min2做比较
			{
				min2 = HT[i].weight; //将权值赋给min2
				*s2 = i; //保存下标p
			}//if
		}//if
	}//for
}//select

//创建最优二叉树
void createHTree(HuffmanTree HT, char* c, int* w, int n) {
	//数组c[0...n-1]和w[0..n-1]存放n个字符及其概率，构造哈夫曼树HT
	int i, s1, s2;
	if (n <= 1) return; //n小于等于1时，返回
	for (i = 1;i <= n;i++) { //根据n个权值构造n棵只有根节点的二叉树
		HT[i].ch = c[i - 1]; //数组下标[i-1]的值赋值给二叉树的结点
		HT[i].weight = w[i - 1]; //将数组下标[i-1]的值赋给二叉树的权值
		HT[i].parent = HT[i].lichild = HT[i].rchild = 0; //构造根结点，且无孩子
	}
	for (;i < 2 * n;++i) { //初始化
		HT[i].parent = 0;
		HT[i].lichild = 0;
		HT[i].rchild = 0;
	}
	for (i = n + 1;i < 2 * n;i++) {
		//从HT[1...n+1]中选择parent为0且weight（权值）最小的两棵树，其中序号为s1,s2
		select(HT, i - 1, &s1, &s2); //扫描数组，找出最小的两个权值的结点
		HT[s1].parent = i;
		HT[s2].parent = i;
		HT[i].lichild = s1;
		HT[i].rchild = s2;
		HT[i].weight = HT[s1].weight + HT[s2].weight;
	}//for
}//createHTree

//根据给定的哈夫曼树，从每个叶子结点出发追溯到树根，逆向找出最优二叉树中叶子结点的编码
void HuffmanCoding(HuffmanTree HT, HuffmanCode HC, int n) {
	//n个叶子结点在哈夫曼树HT中的下标为1~n，第i(1<=i<=n)个叶子的编码存放HC[i]中
	char* cd;
	int i, start, c, f;
	if (n <= 1) return;
	cd = (char*)malloc(n * sizeof(char)); 
	cd[n - 1] = '\0';

	for (i = 1;i <= n;i++) {
		start = n - 1;
		for (c = i, f = HT[i].parent;f != 0;c = f, f = HT[f].parent) {
			if (HT[f].lichild == c) { //当前孩子是不是父结点的左孩子
				cd[--start] = '0'; //是 设定左孩子为0
			}
			else
			{
				cd[--start] = '1'; //不是，设定右孩子为1
			}
		}//for
		//为当前叶子结点的编码申请空间 
		HC[i] = (char*)malloc((n - start) * sizeof(char));
		strcpy_s(HC[i],n-start, &cd[start]); //找到根结点，编码全部生成后，再申请内存并复制字符串
	}//for
	free(cd); //释放临时空间
}//HuffmanCoding

//用最优二叉树进行译码
//非法编码检查
void Decoding(HuffmanTree HT, int n,const char* buff) {
	//利用具有n个叶子结点的二叉树（存储在数组HT中）进行译码，叶子的下标为1~n
	//buff指向二进制位串编码序列
	int root = 2 * n - 1; //根结点 哈夫曼树总结点数
	int p = root;
	while (*buff) {
		if ((*buff) == '0') { //读取编码
			p = HT[p].lichild; //进入左分支
		}
		else if((*buff)=='1')
		{
			p = HT[p].rchild; //进入右分支
		}
		else
		{
			std::cout << "编码不合法1";
			return;
		}
		if (p == 0) {
			cout << "编码不合法！";
			return;
		}
		if (HT[p].lichild == 0 && HT[p].rchild == 0) { //到达叶子结点
			std::cout << HT[p].ch; //输出字符并返回根结点
			p =root; //回到树根
		} //if
		buff++;
	}//while++
	if (p != root) {
		std::cout << "\n编码不完整！";
	}
}//Decoding
```

测试文件：

```
#include"HuffmanTree.h"

int main() {
	int n = 4;

	char c[] = { 'A','B','C','D' };

	int w[] = { 2,3,4,7 };

	int m = 2 * n - 1;

	HuffmanTree HT;
	HuffmanCode HC;

	//创建哈夫曼树
	createHTree(HT, c, w, n);

	// 2. 输出哈夫曼树
	std::cout << "哈夫曼树节点信息：" << endl;

	for (int i = 1; i <= m; i++) {

		std::cout << "下标：" << i
			<< " 权值：" << HT[i].weight
			<< " parent：" << HT[i].parent
			<< " lchild：" << HT[i].lichild
			<< " rchild：" << HT[i].rchild
			<< endl;
	}

	//生成哈夫曼编码
	HuffmanCoding(HT, HC, n);

	std::cout << "\n哈夫曼编码：" << endl;

	for (int i = 1; i <= n; i++) {

		std::cout << c[i] << "："
			<< HC[i] << endl;
	}

	// 4. 测试译码
	string test = "";

	for (int i = 1; i <= n; i++) {
		test += HC[i];
	}

	cout << "\n待译码字符串：" << test << endl;

	cout << "译码结果：";

	Decoding(HT, n, (char*)test.c_str());
	//Decoding(HT, n, const_cast<char*>(test.c_str()));

	cout << endl;


	return 0;
}
```

运行结果：
![](assets/Pasted%20image%2020261218232736.png)
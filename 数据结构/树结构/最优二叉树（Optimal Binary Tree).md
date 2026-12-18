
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
}HuffmanTree[2*MAXLEAFNUM];
typedef char* HuffmanCode[MAXLEAFNUM];
```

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


**哈夫曼编码(Huffman Coding)** : 若对每个字符编制相同长度的二进制码，则称为等长编码。

通常规定：左分支为0，右分支为1。

![](assets/42f0af22f7c769ec64ef18caddcef9f8_720.jpg)

根据上图：

KMP算法是BF算法的改进版
改进:每当匹配过程中出现相比较的字符不相等时，主串不需要回退，而是利用以及得到的“部分匹配”结果将模式串向右”滑动“尽可能远的距离，再继续进行比较。
了解前缀后缀：

	前缀：指的是字符串的子串中从原串最前面开始找，一直找不包含最后一个字符，比如："abcdef"，前缀有a,ab,abc,abcd,abcde
	后缀：指的是字符串的子串从原串最后面开始往前找，一直找到不包含开头字符，比如："abcdef",后缀有f,ef,def,cdef,bcdef

最大公约数：就是前缀和后缀都包含的子串
根据模式串与主串已经匹配好的”部分匹配“，算出两个的最大公约数


$$
设置模式串为:p_{0}\dots p_{m-1} 当模式串中的字符p_{j}与主串中相应的字符s_{i}不相等时，因为模式串里的前j个字符已经与主串里的匹配成功了，这时可以去找两个已经匹配的串里的最大公约数，主串则不需要回退指针。
$$


$$
在kmp算法中，依据模式串的next函数值实现子串的滑动。
若令next[j]=k,则next[j]表示当模式串中的p_{j}与主串中相应字符不相等时，令模式串的p_{next[j]}与主串的相应字符进行比较
$$

next函数的定义如下：

$$
next[j] = \begin{cases}
 & -1 & 当j=0时 \\ \\
 & max & {{k|0<k<j且p_{0}\dots p_{k-1} = {p_{j-k}}\dots{p_{j-1}}} }\\ \\
 & 0 & 其他情况
\end{cases}
$$


![](assets/7ec5e8ad244905e07959e45559329702.jpg)


求模式串的next函数值并存入数组next

```
void Get_next(char* p, char next[]) {
	int i, j, slen;
	slen = strlen(p);
	int i = 0;
	next[0] = -1;
	j = -1;
	while (i < slen - 1) {
		if (j == -1 || p[i] == p[j]) {
			++i;
			++j;
			next[i] = j;
		}
		else
		{
			j = next[i]; //回溯
		}
	}//while
}//Get_next
```

kmp算法：
```
//用kmp算法模式匹配
//利用模式串的next函数，求模式串在主串中从第pos个字符开始的位置
//若匹配成功，返回模式串在主串中的位置，否则返回-1
int Index_KMP(char* s, char* p, int pos, int next[]) {
	int i, j, slen, plen;
	i = pos - 1;
	j = -1;
	slen = strlen(s);
	plen = strlen(p);
	while (i < slen && j < plen) {
		if (i == -1 || s[i] == p[j]) {
			++i;
			++j;
		}
		else
		{
			j = next[j];
		}
	}//while
	if (j >= plen) {
		return i - plen; //返回当前子串位置
	}
	else
	{
		return -1;
	}
}//Index_KMP
```

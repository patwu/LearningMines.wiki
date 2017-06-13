欢迎来到ai扫雷课程

# 开发工具基础

## Vim：

![Vim命令速记](http://www.cr173.com/up/2012-4/2012040910354071972.jpg?_=2816802)
快捷键
+ 编辑模式切换 i
+ 撤销操作    u
+ 选择       v
+ 拷贝       y
+ 粘贴       p

操作命令
+ 保存       :w 
+ 退出       :q
+ 保存退出    :wq
+ 不保存退出  :q!



## Git基础：

* 克隆项目 git clone [网址] 
* 更新项目 git pull
* 还原项目修改 git stash

# Python基础

## 例一

+ 任务：写一个函数count，计算每个格子周围有多少地雷
+ 参数：
    + n_height：棋盘的长
    + n_width：棋盘的宽
    + mines[i][j]：表示位置(i,j)上是否有地雷，1 = 存在，0 = 没有
+ 返回：一个二维数组label

```Python
import numpy
mask = [[-1, -1], [-1, 0], [-1, 1], [0,	 -1], 
         [0,  1], [1, -1], [ 1,	0], [1,	 1]]
def count(n_height, n_width, mines):
	label = numpy.zeros((n_height, n_width))
	for row in range(n_height):
		for col in range(n_width):
			for i in range(len(mask)):
				nrow = row + mask[i][0]
				ncol = col + mask[i][1]
				if nrow in range(n_height):
					if ncol in range(n_width):
						label[row][col] += mines[nrow][ncol]
	return label
```
## 例二

+ 任务：写一个函数gen，生成一个棋盘，其中地雷的位置随机
+ 参数：
    + n_height：棋盘的长
    + n_width：棋盘的宽
    + n_mines：地雷的个数
+ 返回：一个二维数组mines，含义如例一

```Python
import numpy as np
def gen(n_height, n_width, n_mines):
	# 生成 n_mines 个 1, 其余为 0
	stat = [1] * n_mines + [0] * (n_height*n_width-n_mines)
	# 打乱
	stat = np.random.permutation(stat)
	# asarray: 接受任何可以变成数组的参数，返回一个ndarrays
	# reshape: 将数组变成二维数组
	mines = np.asarray(stat).reshape([n_height, n_width])
	return mines
```
## 例三

+ 任务：写一个函数play，将给定坐标的格子翻开，如果这个位置的周围没有地雷，则将周围的格子也连带翻开
+ 参数：
    + row：给定位置的横坐标
    + height：给定位置的纵坐标
+ 返回：一个布尔值，False表示这个位置是类，True表示这个位置不是雷

```Python
import Queue
def play(row, col):
	if mines[row][col] == 1:
		return False
	else:
		queue = Queue.Queue()
		queue.put([row, col])
		show[row][col] = label[row][col]
		while not queue.empty():
			cur = queue.get()
			row, col = cur[0], cur[1]
			if label[row][col] == 0:
				for i in range(len(mask)):
					nrow, ncol = row + mask[i][0], col + mask[i][1]
					if nrow in range(n_height) and ncol in range(n_width):
						if show[nrow][ncol] == -1:
							show[nrow][ncol] = label[nrow][ncol]
							queue.put([nrow, ncol])
		return True
```




# 扫雷Board API
    import board         #引用包
    b=board.Board()        #创建扫雷棋盘
    b.print_board()  #打印扫雷棋盘
    b.play(row,col)  #点击row行col列，返回两个值state和show。
                         #state表示游戏状态：“ready”表示游戏进行中；“fail”表示游戏失败,“success”表示成功完成。
                         #show是2维数组，用整数表示棋盘状态，0-8表示该位置周围雷的数量，-1表示未展开
    b.get_array()    #获取盘面状态，state

# 神经网络API
    import mlp                               #引用包
    X=np.random.randint(low=0,high=2,size=2) #产生一个长度为2的随机整数数组，每个元素最小为0，最大为1
    mlp=mlp.MLP(n_input=2,n_output=2) #创建一个神经网络，有2个输入，输出的决策有2种
    pred,loss=mlp.train(x,y) #将一组数据[x,y]进行训练，返回两个值分别是网络的预测值和训练的误差
    pred,prob=mlp.predict(x) #将待计算的x送入网络，得到网络给出的决策以及决策的概率分布
    mlp=mlp.MLP(n_input=10*8,n_output=2,n_hidden=64) #创建一个较大的神经网络，有80个输入，2个输出，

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

# 扫雷Board API
    import board         #引用包
    b=board.Board()        #创建扫雷棋盘
    b.print_board()  #打印扫雷棋盘
    b.play(row,col)  #点击row行col列，返回两个值state和show。
                         #state表示游戏状态：“ready”表示游戏进行中；“fail”表示游戏失败,“success”表示成功完成。
                         #show是2维数组，用整数表示棋盘状态，0-8表示该位置周围雷的数量，-1表示未展开


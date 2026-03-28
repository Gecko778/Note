# [Modern Robotics](http://hades.mech.northwestern.edu/index.php/Modern_Robotics) 第2-4章（坐标系、正逆运动学）笔记



## Chapter 2 Configuration Space

**configuration**: a specification of the positions of all points of the robot.

**degree of freedom** (dof): 表示一个物体位置需要的最小坐标数

​	门可以开关(但不能上下平移)，只有一个角度(里外)，所以门有1个dof;

​	在一个二维坐标系中，假设A点坐标为(x,y)，那A点就有2个dof(改变x or y);

​	在桌子上的一枚硬币，可以像A点一样<u>平移</u>，也可以进行<u>旋转</u>，所以有3个dof;

### 2.1 Degrees of Freedom of a Rigid Body

rigid body 刚体 (可忽略形变的固体)

一枚放在桌面的硬币，在它上面选定3个点A,B,C

A(xa,ya),B(xb,yb),C(xc,yc)

如果这些点可以单独地被放在任何位置，那么硬币将会有6个dof，每个点两个dof(每个点的x/y坐标都是一个dof，6个坐标就是6个dof)。

但是由于是刚体(不可形变)，也就是说在A点移动的同时(与B的距离d(A,B)是固定不变的)硬币本身不会变化，所以B点也就受到了A点的约束，同样C点也是。

​	先选定A的x和y坐标，这样就有了2个dof;

​	dAB 限定了 B点只能在以dAB为半径的圆上动；这里可以只用一个角度来确定B点的位置，所以只需要一个dof;

​	一旦确定B，C只有两种可能: 以A为圆心、dAC为半径的圆 / 以B为圆心、dBC为半径的圆。但是需要同时满足这两个约束条件的话，只有一个可能性：C点在<u>以A为圆心、dAC为半径的圆</u> 和 <u>以B为圆心、dBC为半径的圆</u> 的交点处。

​	如果再加一个点D呢？此时同时会有d(A,D), d(B,D), d(C,D)这三个约束条件，其中有一个是冗余的(与C冗余原因相同)，也就是没有提供任何新的信息；三个约束中只有两个是独立(independent constraints)的。<u>The two freedoms apparently introduced by the coordinates (xD,yD) are then immediately eliminated by these two independent constraints.</u> 这个原理同样适用于硬币上任何其他新增添的点，也就无需考虑更多的点的情况了。

degrees of freedom = (sum of freedoms of the points) - (number of independent constraints). (2.1)

degrees of freedom = (number of variables) - (number of independent equations). (2.2)

​	这样的规则同样适用于:Determine the number of freedoms of a rigid body in <u>three dimensions</u>. 

  - 先确定A点(xA,yA,zA)
    - 3个坐标 -> 3 dof
  - 然后B点肯定在以A点为球心，dAB为半径的球体上 
    - 套用公式：3个坐标为sum of freedoms of the points，dAB为independent constraint -> 3 - 1 = 2 dof

  - C点最终也会确定在 <u>以A点为球心，dAC为半径的球体</u> 和 <u>以B点为球心，dBC为半径的球体</u> 的交叉点。
    - 套用公式：3个坐标为sum of freedoms of the points，dAC, dBC为independent constraints -> 3 - 2 = 1 dof
  - C点一旦确认，硬币就固定了

总结，3维空间里的刚体一共有6个dof: A点的三个坐标(xA,yA,zA) + 2 angles for B + 1 angle for C

rigid body in <u>three-dimensional</u>：**spatial rigid body** which has <u>6</u> dof

rigid body in <u>two-dimensional</u> plane：**planar rigid body** which has <u>3</u> dof

degrees of freedom = (sum of freedoms of the bodies) - (number of independent constraints). (2.3)

### 2.2 Degrees of Freedom of a Robot

拿门来举例：

- 三维空间中，如果没有铰链，门可以有6 dof; 如果通过铰链连接到墙壁，会有5个 independent constraints，所以只剩1个dof；
- 二维空间中，从上往下看(可以看作一个线段)，如果没有铰链，可以移动、旋转，有3 dof；如果有铰链固定，会有2个 independent constraints，所以最后还有1个dof。

铰链无论在三维还是二维的情况下，都起到了约束作用，从而减少了dof。

**Gr¨ubler’s formula**: By counting the number of rigid bodies and joints, determine the number of dof of a robot.

#### 2.2.1 Robot Joints

**revolute joint(R)** <u>1 dof</u> hinge joint, <u>rotational</u> motion. 旋转运动

**prismatic joing(P)** <u>1 dof</u> sliding / linear joint, <u>translational</u> motion along the direction. 直线的

**helical joint(H)** <u>1 dof</u> screw joint, <u>rotation</u> + <u>translation</u> 旋转+直线的

**cylindrical joint(C)** <u>2 dof</u> inependent <u>translations</u> and <u>rotations</u> 单独地旋转+直线运动

**universal joint(U)** <u>2 dof</u>  <u>a pair of revolute joints</u> orthogonal 正交

**spherical joint(S)** <u>3 dof</u> <u>ball and socket joint</u>  <u>like shoulder joint</u>  肩关节





#### 2.2.2 Gr¨ubler’s Formula

**Closed-chain mechanisms**: closed loop, (e.g a persion standing with both feet on the ground) 

​	Traced from the ground 地面->左腿->腰->右腿->地面

**Open-chain mechanisms** (**serial mechanisms**): Any mechanism without closed loop. 在手在空间自由运动的时候，手臂就是open-chain mechanism

**Proposition 2.2**

​	`N` links, where <u>ground</u> is also regarded as a link

​	`J`: number of joints

​	`m`: number of degrees of freedom of a rigid body 

​		(m=3 for planar mehanisms; m=6 for spatial mechanisms)

​	$fi$:  the number of freedoms of joint i

​	$ci$: the number of constraints of joint i

​	For all i: $fi+ci = m$

Then:
$$
dof = m(N-1) - \sum_{i=1}^{J} ci
$$

$$
= m(N-1) - \sum_{i=1}^{J}(m-fi) 
$$

$$
= m(N-1-J) + \sum_{i=1}^{J}fi
$$

<!--备注：表符号的字符前加'\'-->

1. 先进行joint分类，比如是由几个revolute，几个prismatic......组成的
2. 先看整体，N和J还有m分别是多少
3. 再具体根据每个joint的种类来计算$fi$
4. 最后套用公式累加



**Figure 2.5(a)** kR robot: k revolute joints: N = k + 1(k links + ground), J = k; revolute -> $fi$=1 for all i. So dof = 3((K+1)-1-k)+k = k

**Figure 2.5(b)** 

**Figure 2.5(c)** 

**Figure 2.5(d)** 

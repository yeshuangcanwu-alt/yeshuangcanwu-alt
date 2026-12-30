# 你好，我是 yeshuangcanwu-alt 👋

我在学怎么用 Python 做数学实验。遇到看不懂的公式，我喜欢先换成一个小例子，跑几步，看看每一步到底改变了什么。

I’m learning numerical optimization with Python, one small experiment at a time.

## 最优化方法 · Numerical optimization

### [梯度下降与 Armijo 回溯](https://github.com/yeshuangcanwu-alt/optimization-harness)

**走的步数少，计算量就一定小吗？**

我把三种选步长的方法放在一起比较。在其中一个二次函数上，加入梯度反馈后，比标准回溯多走了 4 步，却少算了 128 次目标函数。

*Gradient descent · Why fewer iterations can still mean more function evaluations.*

[查看实验与轨迹图 →](https://github.com/yeshuangcanwu-alt/optimization-harness#readme)

### [用近端梯度法求解 Lasso](https://github.com/yeshuangcanwu-alt/Lasso-Proximal-Gradient)

**只有 80 次带噪声的观测，能从 160 个变量里找出真正有用的 10 个吗？**

在这次模拟实验里，算法找全了 10 个有效变量，也多选了 1 个。我还检查了求出的解离最优值有多近。

*Lasso regression · Finding relevant variables and checking optimality with ISTA.*

[查看实验与系数图 →](https://github.com/yeshuangcanwu-alt/Lasso-Proximal-Gradient#readme)

---

这两份课程作业都使用了 AI 辅助，具体说明见各项目的 README。  
Both coursework projects include notes on how AI was used.

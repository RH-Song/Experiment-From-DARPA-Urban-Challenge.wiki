This part has three articles.

- [The VictorTango Architecture for Autonomous Navigation in the DARPA Urban Challenge](https://github.com/RH-Song/Experiment-From-DARPA-Urban-Challenge/wiki/3.1-The-VictorTango-Architecture-for-Autonomous-Navigation-in-the-DARPA-Urban-Challenge)
- [Real-time Obstacles Avoidance for Vehicles in the Urban Challenge](https://github.com/RH-Song/Experiment-From-DARPA-Urban-Challenge/wiki/3.2-Real-time-Obstacles-Avoidance-for-Vehicles-in-the-Urban-Challenge)
- [Planning Continuous Curvature Paths Using Constructive Ploylines](https://github.com/RH-Song/Experiment-From-DARPA-Urban-Challenge/wiki/3.3-Planning-Continuous-Curvature-Paths-Using-Constructive-Ploylines)

这一章的组织思路是：首先由第一篇介绍汽车导航（navigation）的整体架构，该架构由感知-决策-状态监控-通信构成。有了整体框架，但是高层级的路径规划所规划出来的路径在某些时候不可行，为了解决这个问题，第二篇介绍了实时的局部规划。实时的局部规划可以解决来动态环境中的避障问题，但是在选取路径时会选择长度最短的路径，但是长度最短的路径不能总是保证平滑、自然和可驾驶，于是有了第三篇的运动规划（motion planning），利用构造性折线来规划连续曲线路径，使得创造的路径满足：平滑、自然和可驾驶的特性。
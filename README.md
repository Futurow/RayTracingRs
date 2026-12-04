# RayTracingRs
使用rust实现的软光线追踪
### 分支介绍
- **book1**分支  实现了**Ray Tracing in One Weekend**书中的基本内容
- **book2**分支  实现了**Ray Tracing: The Next Week**书中的基本内容

### 效果展示
#### book1分支最终效果
![book1效果图](png/imageFinal.png)

#### book2分支效果
##### 最终场景
![最终场景](png/最终场景.png)
##### 运动模糊
![运动模糊](png/运动模糊.png)
##### BVH效果
相同设置下，同时启动两个程序(有无BVH)
- 有BVH的执行时间为: 401.0845981s
- 无BVH的执行时间为: 1286.6015396s
##### 纹理效果
###### 在棋盘格上的球体们
![在棋盘格上的球体们](png/在棋盘格上的球体们.png)
###### 双棋盘格球体
![双棋盘格球体](png/双棋盘格球体.png)
###### 大理石材质
![大理石材质](png/大理石材质.png)
##### 贴图效果
![地球贴图](png/贴图.png)
##### Cornell_Box与烟雾
![Cornell_Box与烟雾](png/Cornell_Box与烟雾.png)

### 参考文档
[Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html)

[Ray Tracing in One Weekend V3.0中文翻译](https://zhuanlan.zhihu.com/p/128582904)

[Rust Ray Tracing in One Weekend - Rust一周末光线追踪](https://zhuanlan.zhihu.com/p/659982592)

[Rust语言圣经(Rust Course)](https://course.rs/about-book.html)
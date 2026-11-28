---
title: BFS
date: 2026-09-14 19:39:32
tags:
  - BFS
categories:
  - 算法学习
---

## BFS标记棋盘已有联通块
```C++
void bfs(dot d){
    queue<dot>q;q.push(d);
    vis[d.x][d.y]=1;
    while(q.size()){
        dot t=q.front();
        q.pop();
        for(ll i=0;i<4;i++){
            ll nx=t.x+xx[i],ny=t.y+yy[i];
            if(nx<1||nx>n||ny<1||ny>m){continue;}
            if(gh[nx][ny]==0||vis[nx][ny]){continue;}
            q.push({nx,ny});
            vis[nx][ny]=1;
        }
    }
```
用visited数组与BFS算法标记已有的所有联通块

### BFS的算法题
```C++
#include<bits/stdc++.h>
using namespace std;
const int MN=4e4+1;
vector<int>a[MN];
int TE,FE,S,TFE,T,F,N,M,x,y,ans=INT_MAX,RT[MN],RF[MN],RN[MN],V[MN];
void bfs(int start,int times,int arr[])
{
    queue<int>q;
    V[start]++;
    q.push(start);
    while(!q.empty()){
        x=q.front();
        q.pop();
        for(auto& y:a[x])
        {
            if(V[y]==times)continue;
            arr[y]=arr[x]+1;
            V[y]++;
            q.push(y);
        }
    }
}
int main( )
{
    cin>>TE>>FE>>S>>T>>F>>N>>M;
    TFE=TE+FE-S;
    for(int i=0;i<M;i++)
    {
        cin>>x>>y;
        a[x].push_back(y);a[y].push_back(x);
    }
    bfs(N,1,RN);
    if(!V[T]||!V[F]){
        cout<<-1;return 0;
    }
    bfs(T,2,RT);
    bfs(F,3,RF);
    for(int i=1;i<=N;i++)
    {
        if(V[i])
        ans=min(ans,RT[i]*TE+RF[i]*FE+RN[i]*TFE);
    }
    cout<<ans;
    return 0;
}
```
<mark>题目</mark>
今天是六一节，小度去公园玩，公园一共 NN 个景点，正巧看到朋友圈度度熊也在这个公园玩，于是他们约定好一块去景点 NN。 小度当前所在景点编号为 TT，从一个景点到附近的景点需要消耗的体力是 TETE，而度度熊所在景点编号为 FF ，移动消耗为 FEFE。 好朋友在一块，赶路都会开心很多，所以如果小度和度度熊一块移动(即在相同位置向相同方向移动)，每一步他俩的总消耗将会减少 SS。  
求他俩到景点 NN 时，所需要的总消耗最少是多少？
**提示**
根据题目可以把问题看做，两人于一个点集合，然后到达目标点，两人不汇合即是两人到点集合的特殊情况。
因此我们可以枚举两人到达每一个点的最小距离，通过代码中的bfs来求到每个点的最小路径。以目标点为起始点
可以排除两者到不了目标点的情况，然后再以两者起始点能分别表示出两者到任意点的距离，最后取最小就行了。

### 利用bfs与优先队列来接雨水
大体思路是在给定的矩阵中的边界开始逐步往里推，从四周堵中央
```C++
	priority_queue<Node,vector<Node>,cmp>pq;
    int m=heightMap.size();
    int n=heightMap[0].size();
    vector<vector<bool>> visited(m, vector<bool>(n, false));
    int dir[4][2]={{1,0},{-1,0},{0,1},{0,-1}};
    for(int i=0;i<n;i++){
        pq.push({heightMap[0][i],0,i});visited[0][i]=true;
        pq.push({heightMap[m-1][i],m-1,i});visited[m-1][i]=true;
    }
    for(int i=0;i<m;i++){
        pq.push({heightMap[i][0],i,0});visited[i][0]=true;
        pq.push({heightMap[i][n-1],i,n-1});visited[i][n-1]=true;
    }
```
之后用bfs逐步向邻居扩散，如果遇到高度低的就加上高度差的节水量，并把其节点的高度改为当前高度再入队，
遇到高的就直接入队，我们维护的是最小堆，每次出来比较的时候都是最低高度，也就是说对于一个节点来说，如果它
能存储雨水，那它在第一次处理的时候就已经是最大储水量了，所以标记完再入队，我们加雨水的操作也只对未标记节点。
```C++
while(!pq.empty()){
        Node cur=pq.top();
        pq.pop();
        for(int i=0;i<4;i++){
            int nx=cur.x+dir[i][0];
            int ny=cur.y+dir[i][1];
            if(nx>=0&&nx<m&&ny>=0&&ny<n){
                if(visited[nx][ny]==false){
                    visited[nx][ny]=true;
                    int nh=heightMap[nx][ny];
                    if(cur.h>nh){
                        ans+=cur.h-nh;
                    }
                    pq.push({max(cur.h,nh),nx,ny});
                }
            }
        }
    }
```
#### 最短路径标准打印方法
有时候题目要求我们输出走过路径，我们不可能每次走到一个点就存一个完整数据
使用最多的是用一个数组来存储每一节点的前驱节点，最后通过递归遍历到终点就可以
获得一条路径,下方的pre就是存储前驱节点的矩阵
``` C++
char pre[31][51];   // 全局变量，用于记录到达该点是从哪个方向来的
void print_path(int x, int y){  //打印路径：从(0,0)到(29,49)
    if(x == 0 && y == 0)    return;                         //回溯到了起点，结束递归
    if(pre[x][y] == 'D')    print_path(x - 1, y);           //回溯，向上找到前一个点
    if(pre[x][y] == 'L')    print_path(x, y + 1);           //回溯，向右找到前一个点
    if(pre[x][y] == 'R')    print_path(x, y - 1);           //回溯，向左找到前一个点
    if(pre[x][y] == 'U')    print_path(x + 1, y);           //回溯，向下找到前一个点
    printf("%c", pre[x][y]);                                //最后打印出移动方向
}
```
#### 八数码问题
有8个蚂蚱围成一圈，一个空盘，蚂蚱可以跨越同伴跳一格，也可以只跳一格，初始状态为012345678，最终状态时087654321
由于8个蚂蚱太多，我们可以堪称只有一个空盘在跳，每个状态的下一个状态有4中新状态，我们用map判重后将新状态入队，直到
与目标状态相同
```C++
#include<bits/stdc++.h>
using namespace std;
struct node{
    node(){};
    node(string ss,int tt){s=ss;t=tt;};
    string s;
    int t;
};
map<string,bool>mp;
queue<node>q;
void volve()
{
    node now;
    while(!q.empty()){
        now=q.front();
        q.pop();
        if(now.s=="087654321"){cout<<now.t<<endl;break;}
        int i;
        for(i=0;i<9;i++){
            if(now.s[i]=='0')break;//取出盘子的位置
        }
        for(int j=i-2;j<=i+2;j++){//盘子4个能走的位置
            int k=(j+9)%9;//为了让盘子的索引是合法的，也可以理解为这个操作可以符合我们的环的位置更新
            if(k==i)continue;
        string news=now.s;
        char tmp=news[i];
        news[i]=news[k];
        news[k]=tmp;
        if(!mp[news]){
            q.push(node(news,now.t+1));
            mp[news]=true;
        }
        }
    }
}
int main()
{
    string s="012345678";
    q.push(node(s,0));
    mp[s]=true;
    volve();
    return 0;
}
```
int k=(j+9)%9   这一行的意思是，让我们现在的索引沿着圈跑一圈，由于是环，所以它的相对位置是不变的，但是这样
它能符合我们的一维字符串的索引。

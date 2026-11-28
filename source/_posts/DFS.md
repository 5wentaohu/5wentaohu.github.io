---
title: dfs
date: 2026-11-14 14:08:31
tags:
  - dfs
  - 算法
categories:
  - 算法学习
---
# # 最大路径和
```c++
int maxGain(TreeNode* node){

    if(node==nullptr)return 0;

    int leftGain=max(maxGain(node->left),0);
    int rightGain=max(maxGain(node->right),0);

  
    int newpath=node->val+leftGain+rightGain;
    MaxSum=max(newpath,MaxSum);

    return node->val+max(leftGain,rightGain);

}

```
用左右贡献值来判断节点应该带左子树还是右子树，当前节点的最大路径和就是左右贡献值加上当前节点的值，在每次计算的时候都会将结果与值对比，以保证存储的结果是最大的值。

## <!-## 利用dfs下棋子
```C++
void dfs(vector<dot>g,ll w)

{

    ans.insert(g);
    if(w==0){return ;}
    set<dot>memo;
    for(dot t:g){memo.insert(t);}
    for(dot t:g){
       for(ll i=0;i<4;i++)
        {
            ll nx=t.x+xx[i],ny=t.y+yy[i];
            if(memo.count({nx,ny})){continue;}
            vector <dot>tmp=g;
            tmp.push_back({nx,ny});
            dq(tmp);
            if(check(tmp)){dfs(tmp,w-1);}
        }
    }
}
```
用记忆数组记下每次落下棋子后的棋子图案，直到把棋子落完

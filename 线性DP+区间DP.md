# 线性DP
1. **``road_num``**
	常见于二维
	会有``special_event``，比如障碍点
	``dp[i][j]``表示到某点的路径数
	```cpp
	vector<vector<int>>dp(N,vector<int>(N,0));
	dp[1][1]=1;   //初始化
	
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(isspecial()){
				dospecial();
			}
			else{
				dp[i][j]+=dp[i-1][j];
				dp[i][j]+=dp[i][j-1];   //状态转移
			}
		}
	}
	```
2. **``road_val``**
	常给出``Value``数组
	``dp[i][j]``表示到某点的总价值
	```cpp
	vector<vector<int>>dp(N,vector<int>(N,-INF));
	for(int i=0;i<=max(m,n);i++){
		dp[i][0]=0;
		dp[0][i]=0;
	}   //初始化
	
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(isspecial()){
				dospecial();
			}
			else{
				dp[i][j]=max(dp[i][j],dp[i-1][j]+Val[i][j]);
				dp[i][j]=max(dp[i][j],dp[i][j-1]+Val[i][j]);  //状态转移
			}
		}
	}
	```
3. **``road_step``**
	常给出``Step``数组
	``dp[i]``或``dp[i][j]``或``level``表示到某点的步数
	```cpp
	vector<int>dp(N,0);
	dp[0]=0;   //初始化
	
	for(int i=0;i<n;i++){
		for(int step=1;step<=Step[i]&&i+step<n;step++){
			dp[i+step]=min(dp[i+step],dp[i]+1);
		}
	}   //法一：遍历step
	
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++){
			if(j+Step[j]>=i){
				dp[i]=min(dp[i],dp[j]+1);
			}
		}
	}   //法二：遍历合法回溯点j
	
	vector<int>steps_max_index(N);  //同一层最大index
	int level=0;   //层数（关键优化）：由于步数递
	for(int i=0;i<n;i++){
		steps_max_index[level+1]=max(steps_max_index[level+1],i+Step[i]);
		if(i==steps_max_index[level]) level++;  //由于到达本级最大index，层级自增
	}  //法三：level法（优化时间复杂度）
	
	int cur_max_index=0,next_max_index=0;
	int level=0;
	for(int i=0;i<n;i++){
		next_max_index=max(next_max_index,i+Step[i]);
		if(i==cur_max_index){
			level++;
			cur_max_index=next_max_index;
		}
	}  //法四：level法（同时优化时间和空间复杂度）
	```
# 区间DP
常用于处理区间``value``（用到前缀和）或某种规律
``dp[i][j]``表示区间``[i,j]``间的量
```cpp
vector<vector<int>>dp(N,vector<int>(N,INF));
for(int i=1;i<=n;i++) dp[i][i]=0;  //初始化
for(int len=2;len<=n;len++){
    for(int i=1;i+len-1<=n;i++){
        int j=i+len-1;
		for(int k=i;k<j;k++){
            dp[i][j]=min(dp[i][j],dp[i][k]+dp[k+1][j]+Val[i][j]);  //用前缀和为sum[j]-sum[i-1]
            }
        }
    }
```

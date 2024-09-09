### 1. Create a DataFrame from List 
(https://leetcode.com/problems/create-a-dataframe-from-list/)
```Swift
def createDataframe(student_data: List[List[int]]) -> pd.DataFrame:
    df = pd.DataFrame(student_data, columns = ["student_id","age"])
    return df
```
### 2. get column and row number 
```Swift
def getDataframeSize(players: pd.DataFrame) -> List[int]:
    [r,c] = players.shape
    return [r,c]
```
### 3. SQL: group by & join 
1. group by <br>
`df = employees.groupby(['emp_id','event_day'])['time_spent'].sum().reset_index()` <br>
* `['time_spent']` > optional 这个代表只输出time_spent这一个column <br>
* `reset_index()` > 包括了groupby的variable（'emp_id','event_day'）<br>
* `df.nunique()` > count unique value <br>
2. get unique value, and combine text using , 
* `df2 = df2.groupby('sell_date')['product'].apply(lambda x: ','.join(x.unique())).reset_index()` <br>
3. get additional column with collaboration
* `df = actor_director.groupby(['actor_id','director_id']).size().reset_index(name='cooperation')` <br>
4. join without key 
* `df1 = students.merge(subjects,how='cross')`
5. join table: 
* example: Select the customers whose 'id' is not present in the orders DataFrame's 'customerId' column.<br>
`df = customers[~customers['id'].isin(orders['customerId'])]` <br> 
`customers.merge(orders, left_on='id', right_on='customerId', how='left')`<br>
`merge = merge[merge['customerId'].isna()]`<br>
6. union 2 dataframes:<br>
`pd.concat([df1,df2])`
7. pivot table:\
`df= pd.pivot_table(df, index = ['month'], columns=['city'], values = 'temperature')`
8. unpivot/reshape table:\
`df = df.melt(id_vars = 'product', var_name = 'quarter', value_name = 'sales')`
9. filter + sort:
```Swift 
df_condition = df[df["weight"]>100]
df_condition = df_condition.sort_values(by=['weight'], ascending = False)
return df_condition[['name']]

tweets[tweets['content'].str.len()>15][['tweet_id']]
```

### 4. Text:
1. Starts/End/Contains with value: 
* `employees['bonus'] = employees.apply(lambda x: x['salary'] if x['employee_id']%2!=0 and not x['name'].str.startswith('M') else 0, axis=1)`
* 0 or ‘index’: apply function to each column.
* 1 or ‘columns’: apply function to each row.
2. 只输出start with‘DIAB1‘或者’ DIAB1‘的
* `df = patients[patients['conditions'].str.contains(r'( DIAB1)|(^DIAB1)')]`
3. 以字母开始...
* `df = users[users['mail'].str.match(r'^[A-Za-z][A-Za-z0-9_\.\-]*@leetcode(\?com)?\.com$')]`
* example: https://leetcode.com/problems/find-users-with-valid-e-mails/submissions/1377284792/?envType=study-plan-v2&envId=30-days-of-pandas&lang=pythondata
* explanation: https://medium.com/@siddharthgov01/regular-expressions-from-a-za-z-88cf9cf0abac

### 5. Example of cleanup: 
* https://leetcode.com/problems/article-views-i/?envType=study-plan-v2&envId=30-days-of-pandas&lang=pythondata
```Swift
df = views[views['viewer_id']==views['author_id']][['author_id']]
df = df.rename(columns={'author_id':'id'}).drop_duplicates('id')
df df.sort_values(by='id')
```

### 6. Basic 
1. get 1st 3 rows:<br>
`df.head(3)`
2. get max in a column: <br>
`df = df[df['order_number'] == df['order_number'].idxmax()]` <br>
* To save time, an easy way: <br>
`df = df.sort_values(by=['order_number'],ascending=False)[['customer_number']]` <br>
`df = df.head(1)`
3. get specific columns & rows with conditions:\
`df[df['student_id']==101][['name','age']]`
* Example: 并联用括号 \
`world = world[(world['area']>= 3000000) | (world['population']>= 25000000)][['name','population','area']]` <br>
* Example: 
`result = products[(products.low_fats =='Y') & (products.recyclable =='Y')][['product_id']]`
4. add additional columm:\
`df['bonus'] = df['salary']*2`
5. remove duplicate based on column email:\
`df.drop_duplicates('email',inplace=True)`
> inplace = True: changes the actual list itself while sorting.\
> inplace = False: will return a new sorted list without changing the original.\
> By default, inplace is set to False if unspecified.
6. drop duplicates: \
`df.drop_duplicates(subset=['brand'])`
7. drop na/missing value based on column:\
`df.dropna(subset=['name'])`
8. rename columns:\
`students.rename(columns = {'id':'student_id','first':'first_name'}, inplace = True)` <br> <br>
`list = ['col1_new','col2_new', 'col3_new','col4_new']` <br>
`df.columns = list`
9. convert to int:\
`df.astype({'grade':int})`
10. fill missing value with value:\
`df['quantity']= df['quantity'].fillna(0)`
11. capitalize: <br>
`df['name'] = df['name'].str.capitalize()`


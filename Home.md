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
### 3. Basic 
* get 1st 3 rows: 
`df.head(3)`
* get specific columns & rows with conditions: 
`df[df['student_id']==101][['name','age']]`
* add additional columm: 
`df['bonus'] = df['salary']*2`
* remove duplicate based on column email: 
`df.drop_duplicates('email')`,
`df.drop_duplicates()`,
`df.drop_duplicates(subset=['brand'])`
* drop na/missing value based on column: 
`df.dropna(subset=['name'])`
* rename columns: 
`students.rename(columns = {'id':'student_id','first':'first_name'}, inplace = True)`
> `list = ['col1_new','col2_new', 'col3_new','col4_new']         df.columns = list`
*     


```Swift
```
```Swift
```
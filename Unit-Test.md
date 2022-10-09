### Postman Collection 
[Postman_Collection](https://github.com/rdhineshkumarmca/jit_pay_asgmt/blob/master/src/main/resources/Assignment.postman_collection.json)

***


### Use Case#1: Get User By Id
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194700837-2efa9e9c-0288-4bb1-9333-8ac3c241625e.png)
#### Failure Case: Requested ID is not valid
![image](https://user-images.githubusercontent.com/93537041/194700875-c9250053-f851-4ce5-9922-af1069366d3f.png)

***

### Use Case#2: Create User
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194700911-f998843a-0783-4bdc-91d5-69d834e8cdaf.png)
#### Failure Case: Requested Email is already present
![image](https://user-images.githubusercontent.com/93537041/194701083-dad8dcf7-93c7-429f-88c5-c435d03f7f39.png)

***

### Use Case#3: Update User
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194701211-f20b39cb-3d0f-464a-8050-b36f6267873a.png)
#### Failure Case: Requested UserId is not present
![image](https://user-images.githubusercontent.com/93537041/194701247-8c3aad41-b636-4d0c-86de-1a535bcf2a40.png)

***

### Use Case#4: Get Location By ID
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194737058-f404e620-194a-4e0c-89d0-e02395d2b33a.png)
#### Failure Case: Requested Location ID is not present
![image](https://user-images.githubusercontent.com/93537041/194737077-c56aa570-1c52-4238-84f8-ba455b540deb.png)

***

### Use Case#5: Create Location
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194737104-bce99dd6-313d-4ec5-9c18-3ca9cc9710d5.png)
#### Failure Case: Requested longitude and latitude is already present with respect to userID
![image](https://user-images.githubusercontent.com/93537041/194737125-bef91c7b-e135-430f-ad53-34fbcbf89474.png)

***

### Use Case#6: Get Recent Location By USER ID
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194737371-67b1544e-13f4-49d1-8fd4-99051e754f84.png)
#### Failure Case: Requested User ID is not present
![image](https://user-images.githubusercontent.com/93537041/194737388-5e52d449-84de-48b6-884c-54e393d0b903.png)
#### Failure Case: Requested User ID don't have location
![image](https://user-images.githubusercontent.com/93537041/194737422-fe749ae1-3dd9-4948-9d7f-e5c5e3c0a13c.png)

***

### Use Case#7: Get Location with in date and time range
#### Success Case
![image](https://user-images.githubusercontent.com/93537041/194737485-db26de1a-d327-45b5-86c2-36f2d776ca11.png)
#### Failure Case: There is nothing location found within the range
![image](https://user-images.githubusercontent.com/93537041/194737512-f964a2e2-7ef6-41b6-aa98-dfb155549018.png)
#### Failure Case: Requested User ID is not present
![image](https://user-images.githubusercontent.com/93537041/194737520-2a9e15be-e918-4f60-a785-c482368cf0ad.png)

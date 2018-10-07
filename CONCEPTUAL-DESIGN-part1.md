### Task2.1:For the chosen statement, write the problem definition. 

|problem definition|
|------------------|
|design a suitable cargo robot which helps to transfer goods more efficiently from one multi-storied building to another. Find also power efficient and user friendly. The cargo size should be around 10cmX15cm and height of 15cm with the weight varying between 1-1.5kgs. It should travel vertically, horizontally as well as diagonally for about 60-70cm by carrying 400-500gms of goods. The cost of the cargo should not exceed Rs 4000 and should be power efficient. Senses the goods collects it and drops it at the right destination which is assigned. If at all the goods capacity increases more than 500gms there should be a beep,  so that the we get indication of heavy load on the cargo.|

###  Task 2.2:Write the use case diagram to represent the above system.      

|cargo system|
|------------|
|1)Instruct the machine|
|2)Goods storage|
|3)Destination|      
 
###  Task2.3:Functional structure(write detailed system sub functions for each usecase)

|Usecase 1|Subfunctional list|
|---------|------------------|
| Instruct the machine|**Action done by user**|
||1)On the machine i.e,cargo|
||2)Direct it to move|
||* Action done by machine|
||3)Set the position|
||4)Cargo moves|


|Usecase 2|Subfunctional list|
|---------|------------------|
|Goods storage|* Action done by user|
||1)User provides the necessary goods|
||* Action done by machine|
||2)Senses the goods|
||3)Carry the goods|


|Usecase 3|Subfunctional list|
|---------|------------------|
|Destination|* Action done by user|
||1)User assigns the final destination to reach|
||* Action done by machine|
||2)Cargo starts to move|
||3)Reaches the final destination.
||4)Drops the goods|
||5)Confirm the destination|         
         

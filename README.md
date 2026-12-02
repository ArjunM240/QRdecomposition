# Algorithm for QR Decomposition
## Aim:
To implement QR decomposition algorithm using the Gram-Schmidt method.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1.	Intialize the matrix Q and u
2.	The vector u and e is given by

    ![eqn1](./ex4.jpg)

    ![eqn2](./ex6.jpg)

    ![eqn3](./ex3.jpg)

3.	Obtain the Q matrix   
    ![eqn4](./ex1.jpg)
4.	Construct the upper triangular matrix R
    ![eqn5](./ex2.jpg)



## Program:
### Gram-Schmidt Method
```
'''
Program to QR decomposition using the Gram-Schmidt method
Developed by: Arjun M
RegisterNumber: 26017171
'''
import os 
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
def QR_Decomposition(A):
    A=np.array(A,dtype=float)
    n,m= A.shape
    
    Q =np.zeros((n,m))
    R =np.zeros((m,m))
    
    for j in range (m):
        u = A[:,j].astype(float)
        
        for i in range (j):
            R[i,j]=np.dot(Q[:,i],A[:,j])
            u-=R[i,j]*Q[:,i]
            
        R[j,j]=np.linalg.norm(u)
        Q[:,j]=u/R[j,j]
        
    print("The Q Matrix is")
    print("",Q)
    
    print("The R Matrix is")
    print("",R)
    
a=np.array(eval(input()),dtype=float)
QR_Decomposition(a)

    
```

## Output

<img width="1317" height="785" alt="Screenshot 2026-12-02 085531" src="https://github.com/user-attachments/assets/feeb97b5-390b-4b9f-a1b7-178a12c977e1" />


## Result
Thus the QR decomposition algorithm using the Gram-Schmidt process is written and verified the result.

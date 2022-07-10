## **1. Vector**
Vector is a sequential containers. If the vector is used as function args, there are three manners to pass args: 

#### (a) pass by value, copy
`function1(vector<int> vec)`

#### (b) pass by address reference, no copy
`function2(vector<int> &vec)`

#### (c) pass by pointers, no copy
`function3(vector<int> *vec)`

## **2. Implicit Instantiation**
```CPP
template<typename T>
void Swap( T &a, T &b )
{
    T temp;
    temp = a;
    a = b;
    b = temp;
}

int main()
{
    int a = 10, b = 20;
    Swap( a, b ); // int + template function = function definition (instantiation)
    return 0;
}
```

## **3. Explicit Instantiation**
**[Definition]: ** directly tell the compiler to create specific instantiation of the function.  
[Explicit Instantiation](https://blog.csdn.net/Jxianxu/article/details/124359007)  
```CPP
// template.hpp  
template<typename T>  
class Dylan  
{  
public:  
    Dylan(T t);  
    T m_data;  
};  
```
```CPP
//template.cpp  
#include "template.hpp"  
template<typename T>  
Dylan<T>::Dylan(T t)  
{  
    m_data = t;  
}  

template class Dylan<int>;  // explicit instantiation. 
```
```CPP
//main.cpp  
#include "template.hpp"  
extern template class Dylan<int>;  

int main()  
{  
    Dylan<int> dylan(3);  
    Dylan<float> dylan1(3.0);  // went wrong, no explicit instantiation.  
}  
```
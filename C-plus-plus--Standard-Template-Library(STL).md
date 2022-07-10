## **Vector**
Vector is a sequential containers. If the vector is used as function args, there are three manners to pass args: 

#### (1) pass by value
`function1(vector<int> vec)`

#### (2) pass by address reference
`function2(vector<int> &vec)`

#### (3) pass by pointers
`function3(vector<int> *vec)`

## **Explicit Instantiation**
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

template class Dylan<int>;  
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
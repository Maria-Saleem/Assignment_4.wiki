# What is Interface in java?

An interface in java is a blueprint of a class. It has static constants and abstract methods only.
The interface in java is a mechanism to achieve fully abstraction. There can be only abstract methods in the java interface not method body. It is used to achieve fully abstraction and multiple inheritance in java.

# Why use Java Interface?

There are three main reasons to use interface.

* It is used to achieve fully abstraction.
* By interface, we can support the functionality of multiple inheritance.
* It can be used to achieve loose coupling.


 # Example of interface:

                         interface printable{  
                           void print();  
                         }  
  
                        class A6 implements printable{  
                        public void print(){System.out.println("Hello");}  
  
                        public static void main(String args[]){  
                               A6 obj = new A6();  
                                 obj.print();  
                        }  


                      }  

# Abstract Class in Java:

A class that is declared with abstract keyword. It can have abstract and non_abstract methods. 
If a class contain any abstract method then the class is declared as abstract class. It is never
instantiated. It is used to provide abstraction.

# Syntax:

           abstract class class_name { }

# Abstract Methods:

A method that is declared as abstract and does not have implementation is known as abstract method.

## Example:

abstract void printStatus();

## Example of abstract class that has abstract method:

abstract class Bike{  
  abstract void run();  
}  
  
class Honda4 extends Bike{  
void run(){System.out.println("running safely..");}  
  
public static void main(String args[]){  
 Bike obj = new Honda4();  
 obj.run();  
}  
} 

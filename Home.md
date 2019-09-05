Welcome to the ARM_Drivers wiki!

**this project shows how create the operating system by systick core peripheral  in ARM and its role to schedule the tasks  in another word it is the timer when fire the interrupt after certain period of time the ISR(interrupt service routine)**
**and this timer is separated and abstracted from an application layer,by the modularity of the implementation of code 

the struct is called (((task_t))):to take the all properties of a certain task like Required function, period, priority, offset(first delay)**
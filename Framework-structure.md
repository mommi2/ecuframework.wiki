The framework structure is a simple tree structure and is composed of two fundamental elements for the operation of the application: **Modules Central Unit** (_MCU_) and **Module**.

The **MCU** is the beating heart of the entire **ecuframework**, it allows communication between the modules and is the support base for the modules associated with it. There is no limitation on the number of modules it can manage, but the hardware on which your application will run will certainly be

The **Module** is the entity that performs certain actions dictated by us through patterns that we will see later and can send data to another through the MCU. This entity is very important as it allows us to divide our project into many parts that communicate with each other, greatly simplifying our application
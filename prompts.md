# prompts

1. im building a carpark management system in java with Vehicle as base class and Car and ElectricCar as subclasses can you explain how i should structure the classes and methods

2. in my Vehicle class i have licensePlate and zone as private variables how do i do proper encapsulation and constructor chaining with this() so ground floor is the default zone explain how to do it

3. i want to overload calculateFee method so one takes just hours and another takes hours with discount how does method overloading work in java explain it to me

4. in my ElectricCar subclass i need to add a 3 euro charging fee to the normal fee should i use super.calculateFee() inside my overridden method explain how to do it

5. i want to park multiple vehicles at once using varargs like Vehicle... vehicles how do i loop through the varargs and add them to my ArrayList explain how to do it

6. i created a Billable interface with calculateFee method how do default methods and private helper methods work inside an interface explain it to me

7. i created a custom checked exception CarParkFullException extending Exception how do i throw it when parkedVehicles size reaches 5 and handle it with try catch explain how to do it

8. i want an unchecked exception InvalidStayException if someone enters negative hours how is unchecked exception different from checked and how do i throw it explain it to me

9. in my ParkingZone enum i have GROUND_FLOOR ROOFTOP and VIP_UNDERGROUND how do i store the hourly rate inside each enum constant with a constructor and getter explain how to do it

10. in my OwnerProfile class i know Date is mutable so someone can modify it from outside how do i do defensive copying in constructor and getter using getTime() explain how to do it

11. i want to use java record for ParkingTicket to store ticketId plate hours and totalPaid how does a record work and why is it better than normal class explain it to me

12. in my filter method i want to use Predicate<Vehicle> and java stream filter to show cars in a specific zone how do i write the lambda and method reference Vehicle::getVehicleSummary explain how to do it

13. i want to make Vehicle a sealed class that only permits Car and ElectricCar why does the compiler require Car and ElectricCar to be final explain how sealed classes work in java

14. for java 27 preview feature JEP 532 primitive pattern matching in switch how do i match primitive int hours with when guard clauses to categorize stay duration explain how to do it

15. in my generateDailyReport method how do i use StringBuilder append instead of plus operator for building the report string explain why its better

16. here is the code i wrote for my classes [paste code] can you check if my encapsulation and polymorphism follow clean OOP design and explain where i can improve


This is a website for my wife’s wig styling and repairing business. There are a bunch of repairs and styling options that my wife offers. 


The models in this business are the 
1-	Customer (first name, last name, email address, phone number)
2-	Appointment (which repair/style, what time, which customer) (I don't want to let the customer choose the time because 1-I have no idea how to do 
        it and 2- it has to be compatible with my wife's schedule so I want her to assign the customer to the time slot)
3-	Reviews ( The customer that’s writing the review, the actual review, how many stars)


The relationships between models:
Customer
	Has_many  :appointments
	Has_many :reviews
End 

Appointment
	Belongs_to  :customer 
End 

Reviews
	Belongs_to :customer
End 



The different pages
1-	About us/ What we do/before and after pictures
2-	The different services that we offer + Request an appointment/consultation form
3-	Contact us form for any questions (This should be in the footer)
4-	There should be a Instagram link linking to my wife’s Instagram account (this should also be in the footer)

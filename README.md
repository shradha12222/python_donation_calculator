# python_donation_calculator
# calculate the donation amount of the employee based on percent of salary that they want to donate.
 # write a program for donation calculator
 salary=float(input("enter your salary"))
donate=int(input("How donation you like to give us?percent of salary 10,12 or 15 ?"))
 no_emp=int(input("how many employee want to donate "))
 donation=salary*donate/100
 total_amount=no_emp*donation
 new_total=round(total_amount)
 print(f"your donation is {donation} as per 1 employee and the total amount as per {no_emp} employee is {new_total}")

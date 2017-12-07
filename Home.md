Welcome to the Eleave wiki!

## Frontend
* Sign up (company)
* Admin console
* User console

## Backend
* **Sign up**   =======> AB
   1. Company registration credentials
   2. Billing system integration
* **Admin Console**    ========> Rockson
   1. Department creation
***
     _Fields in department table
***

       1. id
       2. dept_name
       3. created_date

     
   2. User creation ==> (User Groups: Admin, Manager, Supervisor, User)
***
     a.Fields in user table
***
       1.id
       2.staff_id
       3.first_name
       4.last_name
       5.other_names
       6.date_of_birth
       7.gender
       8.phone_number
       9.email
       10.address
       11.ug_id foregn key from usergroup table

   3. Role/Privilege 
***
     a.Fields in usergroup table
***
      1.id
      2.group_name
   4. Account management

_Types of Leaves_
   1. Annual
   2. Medical 
   3. Maternity
   4. Casual
   5. Forced

* **Reports**   =======> Eric
  1. Department: Staff list, Accumulated leave days, Approved leave, Leaves pending approval, Leaves rejected
  2. User Report: Accumulated leave days to date, Spent leave, Previous years' outstanding leave, This years leave entitlement
  3. HR Report: All above + User leave encashment, Total leave encashment

* **User Console**     ====== AB
  1. View profile
  2. Edit profile (Contact, email, address)
  3. Reset/change password
  4. View user reports
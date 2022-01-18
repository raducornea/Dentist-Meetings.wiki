## Mission

The aim is to implement a database that allows viewing, adding, updating, and deleting, compliance with certain constraints, to facilitate the orientation of the trilogy formed by clients, centers, and dentists. In short, we are working with Dentists, Clients, Centres, and Meetings.

## Motivation

Because more people want to make the most of their time, an application that manages the appointments solves their problem. It also solves the problem centers, dentists, and clients have. There are frequent situations where clients are less responsible about their meetings, either because they forget they have a meeting or are not very interested, dentists who are messy when it comes to their time. Therefore, a schedule, or rather a scheduling system, could solve this problem once and for all.

## Technologies Used

On the front-end side, I used Java FX and SceneBuilder frameworks and used Java language mainly.
On the back-end side, I decided to use Oracle SQL Developer. Inside the application, I had established the connection to the database (in Databases class).

## Diagrams
![](https://imgur.com/bnghVgI)
![](https://imgur.com/Z8ouiIw)

## Requirements

- Dentists - obviously we need dentists to work in dental offices;
- Dentist Details - are necessary, precisely to determine who will take over from the clients, but also the contact information provided in critical situations;
- Centres - will be in different places, and each center has its name and location;
- Agreements - based on the centers, dentists will have contracts at various centers. Because people can work in different places at different times, dentists have the facility to make more contracts in more centers;
- Clients - they are the source of income for dentists, but also those who need medical care in terms of the oral cavity;
- Client Details - to be easily contacted and to be found on time, they are required to provide some personal data of an informative nature to the center (or centers) to which they are registered;
- Meetings - it is the table which Clients are appointed to meet their Dentists. Before committing to insert a Meeting into the table, the Centre and the Dentist must be in relation -> They will make a meeting. Furthermore, the appointment must also be associated with a Client. It will have in its composition a beginning, an end date, as well as the actual problem for which the patient came.

## Functional description of the app

- Registration of Clients, Dentists, Centers, Agreements, Meetings, Client Details, Dentist Details
- Scheduling updates according to Agreements and Clients, which have logic correlated with reality
- View Meetings or other relevant details from the spectrum of Meetings with Dentists
- Dentists can go to other dentists, so be Clients

## The logic behind the scenes

Only type 1 to n and 1 to 1 relationships exist in this database.

The table Clients contain ID, Name, and First Name. He connects with the Details 1 to 1 precisely because the Details contribute to the identification of the Client. Each Client has several Meetings, being able to be from 1 to n. The Name and Surname must have length > 1. All three fields must be Not Null, Primary Key on ID, and Unique (on Name AND First Name). There is Auto Increment on ID. Clients play a crucial role in the spirit of the problem: without them, there would be no need for dentists, so none of the other tables. A Client is a person who has a problem and needs someone to solve it, and that person is the Dentist, in our case. But to get to the Dentist, other parts are required.

The following fields are introduced into the Client Details table: Date of Birth, City, Country, Mail, and PID (Personal ID, or CNP). The imposed constraints are of Check type (PID has length = 13, Date of Birth is between 01.01.1900 and 18.11.2021, City and Country have dimension > 1, and the Mail respects a specific Regex format). There is also Not Null (at all) and Unique (on PID and Email), but also Foreign Key with Clients. The purpose of such a table is to provide additional but helpful information in specific situations.

Name, Surname, and ID are necessary for Dentists. The constraints are similar to those of the Clients. The difference is that connections are with Dentist Details (1 to 1) and Contracts (1 to n - because a Dentist can be in several Centers). It has Auto Increment implemented. They are the solution due to which the Clients enjoy a beautiful and healthy smile.

In Dentist Details, there is PID, Email (with constraints similar to the Customer Details table). In addition, there are the fields of Qualification, Specialization, and Years of Experience, which have been subject to constraints such as length > 1, Not Null (all), Foreign Key with Dentists. The details of the dentists have the role of identifying the critical features. An important aspect is that a Dentist can be in the situation of going to other Dentists (so, to become a Client). The Dentists and Clients tables can therefore include information from the other table.

Another important table is Centers, which contains Name, ID, Location, Phone. Constraints of type Primary Key for ID, Unique for Phone, Name, but also of type Check for Name of center (length > 1), Location (length > 1) and Phone (length = 1) were added. The Auto Increment mechanism is present. It has a 1 to n link with Agreements. A Center can have more Dentists, hence, more Agreements. The purpose of Centers is to direct the Clients to the Dentists, in a commonplace to meet.

The Agreements table has two Foreign Keys (with Centers and Dentists). There are Not Null constraints for each field, a Primary Key for ID, Unique constraint for Dentists, and Centers. With each contract made by the Centers and Dentists, various appointments may occur (Relationship from 1 to n). Auto Increment is present. Initially, there is a direct link between the Centers and the Dentists (m: n relationship, each Dentist can be at several Centers, but each Center can also have several Dentists). The Problem was normalized using Agreements (between Centers and Dentists). His role is to establish future Meetings with Clients.

The table that proposes and the title of the topic, Meetings (Schedule), contains the Schedule Start Date, the Schedule End Date, the Problem in detail. The table has 2 Foreign Keys with Agreements and Clients. The purpose is to make the meeting between the Dentist (at a Center) and the Client. There are data constraints: to be greater than the system date, using Trigger, the Programming Start Date to be less than the Programming End Date. The Meeting Problem field must also be filled, being Not Null. Initially, there is a direct connection between Clients and Dentists (m: n relationship, each Client could be at more Dentists, and each Dentist could have more Clients), but in combination with the Meetings table, a beautiful connection is present between Clients, Dentists, and Centers. The meetings represent appointments at the Dentist for specific Clients. When trying to insert in the table, they will first check if there are already appointments made, and if they are not, the query gets placed in the table.

![](https://i.imgur.com/bnghVgI.png)
![](https://i.imgur.com/Z8ouiIw.png)

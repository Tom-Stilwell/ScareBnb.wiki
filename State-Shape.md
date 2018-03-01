## Tables

### Homes

id: integer  
host_id: integer // foreign key to users table  
title: string  
description: text  
rules: text  
cancellations: text  
baths: integer  
location: string  
price: integer  
occupancy: integer  
beds: integer  
baths: integer  
availability: [Date1, Date 2, Date3, Date4, Date5] // ARRAY?!  

### HomeReservationRequests
id: integer  
home_id: integer // foreign key to homes table  
user_id: integer // foreign key to users table  
start_date: date
end_date: date
status: string  

### Amenables Join Table
id: integer  
home_id: integer // foreign key to homes table  
amenity_id: integer // foreign key to amenities table  

### Amenities
id: integer // ActiveRecord Assigned  
name: string  

### Users
id: integer // ActiveRecord assigned  
username: string  
password_digest: string // BCrypt::Password.create  
birthday: date  
location: string  
email: string  
phone: string  
work: text  
school: text  
languages: string  
connected_account_url: string  
created_at: string // ActiveRecord assigned via timestamps  
plus_member: boolean  


### Reviews
id: integer // ActiveRecord assigned  
reviewer: integer // foreign key to users table  
accuracy_stars: integer  
communication_stars: integer  
cleanliness_stars: integer  
location_stars: integer  
checkin_stars: integer  
value: integer  
created_at: string // ActiveRecord assigned via timestamps  

### Messages
id: integer  
subject: string  
body: text  
receiver_id: integer // foreign key to users table  
sender_id: integer // foreign key to users table  
starred: boolean  
unread: boolean  
pending_request: boolean  
reservation: boolean  
archived: boolean  
created_at: string // from timestamps  

### Saveable Polymorphic Table
id: integer  
user_id: integer // foreign key to users table  
home_id: integer // foreign key to homes table  
experience_id: integer // foreign key to experiences table (*** am I doing this ***)  

### Reports
id: integer  
submitter_id: integer // foreign key to users table  
recipient_id: integer // foreign key to users table  
reason: text   


### State Shape
```
{
  entities: {
    homes: {
      1: {
        id: 1,
        host_id: 47,
        title: "",
        description: "",
        rules: "",
        cancellations: "",
        baths:
        location: ""
        price:
        occupancy: 4,
        beds: 3,
        baths: 2,
        location: "",
        price: 45,
        reviews: [46, 199, 230, 457],
        amenities: [1, 13, 15],
        availability: [Date1, Date 2, Date3, Date4, Date5] // Would taken or available dates make more sense?
      },
      2: {
        id: 2,
        host_id: 47,
        title: "",
        description: "",
        rules: "",
        cancellations: "",
        baths:
        location: ""
        price:
        occupancy: 4,
        beds: 3,
        baths: 2,
        location: "",
        price: 45,
        reviews: [46, 199, 230, 457],
        amenities: [1, 13, 15],
        availability: [Date1, Date 2, Date3, Date4, Date5]
      },
      3: {
        id: 3,
        host_id: 47,
        title: "",
        description: "",
        rules: "",
        cancellations: "",
        baths:
        location: ""
        price:
        occupancy: 4,
        beds: 3,
        baths: 2,
        location: "",
        price: 45,
        reviews: [46, 199, 230, 457],
        amenities: [1, 13, 15],
        availability: [Date1, Date 2, Date3, Date4, Date5]
      }
    },
    users: {
      11: {
        id: 11,
        username: "best_renter",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-
                  Parrot-Bird-410144.jpg",
        location: "Palo Alto, California",
        email: "tommyboy@aol.com",
        phone: "314-712-9999,
        work: "I bartend on the weekends",
        school: "Colgate University,
        languages: ["Spanish", "French", "Russian"]
      }
      23: {
        id: 23,
        username: "best_renter",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-
                  Parrot-Bird-410144.jpg",
        location: "Palo Alto, California",
        email: "tommyboy@aol.com",
        phone: "314-712-9999,
        work: "I bartend on the weekends",
        school: "Colgate University,
        languages: ["Spanish", "French", "Russian"]
      },
      25: {
        id: 25,
        username: "best_renter",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-
                  Parrot-Bird-410144.jpg",
        location: "Palo Alto, California",
        email: "tommyboy@aol.com",
        phone: "314-712-9999,
        work: "I bartend on the weekends",
        school: "Colgate University,
        languages: ["Spanish", "French", "Russian"]
      }
    }
  },
  ui: {
    loading: true/false,
    modals: ["sign_up", "log_in"],
    dropdowns: ["messages", "become a host", "saved", "trips"],
    searches: ["main_search"]
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservationForm: ["Date Range can't be blank"]
  },
  session: {
    id: 61,
    username: "benny_hannah",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
    plus_member: false
  }
  filters: {
    byDates: [Date1, Date2],
    byLocation: "Staten Island, New York",
    byPrice: [80, 120],
    byBeds: [3, 4],
    byGuests: [5, 7]
}
```
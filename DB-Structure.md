### User
  * private long userId;
  * private String userName;
  * private String userPhone;
  * private String userPassword;
  * private String userMail;
  * private String userPhoto;
  * private List<Car> userCars;
***
### Car
  * private long carId;
  * private String carName;
  * private String carColour;
  * private String carPhoto;
  * @JoinColumn(name = "user_id")
***
### Point
  * private long pointId;
  * private String pointUSName;
  * private String pointRUName;
  * private String pointUKName;
***
### Trip
  * private long tripId;
  * @JoinColumn(name = "user_id") - passenger/driver/creator
  * @JoinColumn(name = "car_id")
  * private String tripDateTime;
  * private List<TripPoint> tripTripPoints
  * private List<User> tripUsers - passengers
***
### TripPoint
  * private long tripPointId;
  * @JoinColumn(name = "trip_id")
  * private int tripPointSequence;
  * @JoinColumn(name = "point_id") tripPointPoint;
***
### TripPassenger
  * private long passengerId;
  * @JoinColumn(name = "trip_id")
  * @JoinColumn(name = "user_id")
***
### TripMessage
  * private long messageId;
  * @JoinColumn(name = "tripPassenger_id")
  * private String messageText;
***
### Feedback
  * private long feedbackId;
  * @JoinColumn(name = "trip_id")
  * @JoinColumn(name = "tripPassenger_id")
  * private String messageText;
***

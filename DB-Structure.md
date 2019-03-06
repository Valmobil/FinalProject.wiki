User
  private long userId;
  private String userName;
  private String userPhone;
  private String userPassword;
  private String userMail;
  private String userPhoto;
  private List<Car> userCars;

Car
  private long carId;
  private String carName;
  private String carColour;
  private String carPhoto;
  @JoinColumn(name = "user_id")

Trip
  private long tripId;
  @JoinColumn(name = "user_id") - passenger/driver/creator
  @JoinColumn(name = "car_id")
  private String tripDateTime;
  @JoinColumn(name = "destination_id") tripFrom;
  @JoinColumn(name = "destination_id") tripTo;
  private List<Point> tripListMiddlePoints;
  private List<User> tripUsers - passengers

MiddlePoint
  private long middlePointId;
  @JoinColumn(name = "trip_id")

Passenger
  private long passengerId;
  @JoinColumn(name = "trip_id")
  @JoinColumn(name = "user_id")

Message
  private long messageId;
  @JoinColumn(name = "passengerid")
  private String messageText;

Feedback
  private long messageId;
  @JoinColumn(name = "passengerid")
  private String messageText;

Point
  private long pointId;
  private String pointUSName;
  private String pointRUName;
  private String pointUKName;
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
  @JoinColumn(name = "user_id")
  @JoinColumn(name = "car_id")
  private String tripDateTime;
  private String tripFrom;
  private String tripTo;
  private String tripListMiddlePoints;
  private List<User> tripUsers - passengers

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
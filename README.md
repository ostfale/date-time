# Mastering Java Date and Time with Quarkus: Build a Fun Birthday API Across Calendars and Planets

-> https://www.the-main-thread.com/p/java-date-time-quarkus-birthday-api-tutorial <br>
-> https://github.com/myfear/ejq_substack_articles/tree/main/age-everywhere


Learn how to handle Java’s java.time API, work with world calendars, and compute planetary ages by turning a birthday into a Quarkus application.
APIs usually handle invoices, orders, or users. Rarely do they deal with something as personal as your birthday. But dates and times are hard, and 
age calculations reveal almost every pitfall in the Java java.time API. In this hands-on tutorial we’ll turn a birthday into a playground for learning:

+ Compute your age in different units (seconds, days, years)
+ Express it across multiple calendars (ISO, Japanese, Chinese, Islamic)
+ Project it onto planetary years (Mercury, Mars, Jupiter).
+ Show the same instant worldwide, so you see when you were born in New York, Tokyo, or São Paulo.

We’ll add two extra libraries:
+ ICU4J for the Chinese lunisolar calendar
+ ThreeTen-Extra for additional temporal helpers


## see

-> http://localhost:8080 <br>
-> http://localhost:8080/q/swagger-ui/

run: curl "http://localhost:8080/age?dob=1984-09-27&tz=Europe/Berlin" | jq

# Protocol Documentation

## Table of Contents
* [Booking.proto](#Booking.proto)
 * [Booking](#com.example.Booking)
 * [BookingStatus](#com.example.BookingStatus)
* [Customer.proto](#Customer.proto)
 * [Address](#com.example.Address)
 * [Customer](#com.example.Customer)
* [Vehicle.proto](#Vehicle.proto)
 * [Manufacturer](#com.example.Manufacturer)
 * [Model](#com.example.Model)
 * [Vehicle](#com.example.Vehicle)
 * [Vehicle.Category](#com.example.Vehicle.Category)



<a name="Booking.proto"/>
## Booking.proto
<a style="float: right;" href="#top">Foo</a>

<a name="com.example.Booking"/>
### Booking

Represents the booking of a vehicle.

Vehicles are some cool shit. But drive carefully!

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| vehicle_id | int32 | required | ID of booked vehicle. |
| customer_id | int32 | required | Customer that booked the vehicle. |
| status | BookingStatus | required | Status of the booking. |
| confirmation_sent | bool | required | Has booking confirmation been sent? |
| payment_received | bool | required | Has payment been received? |


<a name="com.example.BookingStatus"/>
### BookingStatus

Represents the status of a vehicle booking.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | int32 | required | Unique booking status ID. |
| description | string | required | Booking status description. E.g. &quot;Active&quot;. |



<a name="Customer.proto"/>
## Customer.proto
<a style="float: right;" href="#top">Foo</a>

<a name="com.example.Address"/>
### Address

Represents a mail address.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| address_line_1 | string | required | First address line. |
| address_line_2 | string | optional | Second address line. |
| address_line_3 | string | optional | Second address line. |
| town | string | required | Address town. |
| county | string | optional | Address county, if applicable. |
| country | string | required | Address country. |


<a name="com.example.Customer"/>
### Customer

Represents a customer.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | int32 | required | Unique customer ID. |
| first_name | string | required | Customer first name. |
| last_name | string | required | Customer last name. |
| details | string | optional | Customer details. |
| email_address | string | optional | Customer e-mail address. |
| phone_number | string | repeated | Customer phone numbers, primary first. |
| mail_addresses | Address | repeated | Customer mail addresses, primary first. |



<a name="Vehicle.proto"/>
## Vehicle.proto
<a style="float: right;" href="#top">Foo</a>

<a name="com.example.Manufacturer"/>
### Manufacturer

Represents a manufacturer of cars.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | int32 | required | The unique manufacturer ID. |
| code | string | required | A manufacturer code, e.g. &quot;DKL4P&quot;. |
| category | Manufacturer.Category | required | Manufacturer category. |
| details | string | optional | Manufacturer details (minimum orders et.c.). |


<a name="com.example.Model"/>
### Model

Represents a vehicle model.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | string | required | The unique model ID. |
| model_code | string | required | The car model code, e.g. &quot;PZ003&quot;. |
| model_name | string | required | The car model name, e.g. &quot;Z3&quot;. |
| daily_hire_rate_dollars | sint32 | required | Dollars per day. |
| daily_hire_rate_cents | sint32 | required | Cents per day. |


<a name="com.example.Vehicle"/>
### Vehicle

Represents a vehicle that can be hired.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | int32 | required | Unique vehicle ID. |
| model | Model | required | Vehicle model. |
| reg_number | string | required | Vehicle registration number. |
| mileage | sint32 | optional | Current vehicle mileage, if known. |
| category | Vehicle.Category | optional | Vehicle category. |
| daily_hire_rate_dollars | sint32 | optional | Dollars per day.Taken from model if unspecified. |
| daily_hire_rate_cents | sint32 | optional | Cents per day.Taken from model if unspecified. |


<a name="com.example.Vehicle.Category"/>
### Vehicle.Category

Represents a vehicle category. E.g. &quot;Sedan&quot; or &quot;Truck&quot;.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| code | string | required | Category code. E.g. &quot;S&quot;. |
| description | string | required | Category name. E.g. &quot;Sedan&quot;. |




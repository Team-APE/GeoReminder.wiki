Welcome to the GeoReminder wiki!

This is our architecture

# GeoReminder

## Models

### User

|    Key      |   Type|
|-------------|-----------|
|id | **Serial ID**|
|username   | **String Required**|
|password    | **String Bcrypted Required**|
|reminders   | **Array with Reminder**|

### Reminder

|    Key      |   Type|
|-------------|-----------|
|title   | **String Required**|
|notes    | **String**|
|created_at | **Date**|
|location   | **Location Reference Required**|

### Location

|    Key      |   Type|
|-------------|-----------|
|address| **String Required**|
|city | **String**|
|state | **String**|
|lat | **String**|
|lon | **String**|

## Views

### Login / Sign Up

Logs user in or Sign up

### User Main Page

Display all reminders. Can filter reminders based on location (city, state...).

User can toggle between map view and list view.

Renders a map with pins representing reminders.

When user clicks on the pin, a popup will display details of the reminder.

If user clicks "Add" button, a modal pops up with form to create new reminder.

## Endpoints

### /api/user

#### **GET** /api/user/:id

##### Get reminders of specific user

Response

```javascript
{
	username: 'string',
	reminder: [{reminder_obj}, {reminder_obj}]
}
```

---

**POST** /api/user

##### Create new user

Request

```javascript
{
	username: 'string',
	password: 'string'
}
```

Response

```javascript
{
	id: 'id_num'
}
```

---

~~**PUT** /api/user/:id~~

Request

Response

---

~~**DELETE** /api/user/:id~~

Request

Response

---

### /api/reminder

**GET** /api/reminder/:id

##### Get reminder details

Response

```javascript
{
	title: 'title',
	notes: 'note_string',
	created_at: 'Date obj',
	location: {location_obj}
}
```

---

**POST** /api/reminder

##### Create new reminder

Resquest

```javascript
{
	title: 'title',
	notes: 'notes',
	location: {location_obj}
}
```

Response

```javascript
{
	title: 'title',
	notes: 'notes',
	location: {location_obj},
	created_at: 'Date obj'
}
```

---

**PUT** /api/reminder/:id

##### Edit a reminder

Resquest

```javascript
{
	title: 'title',
	notes: 'notes',
	location: {location_obj}
}
```

Response

```javascript
{
	title: 'title',
	notes: 'notes',
	location: {location_obj},
	created_at: 'Date obj'
}
```

---

**DELETE** /api/reminder/:id

##### Removes a reminder

Response

```javascript
{
	hasError: false
}
```

---


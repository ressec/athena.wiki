## Message Protocols

This topic is to describe and explain how you can write your own **message protocols** with the Heliosphere's Athena framework. There are two ways to do that, the first one is to create dedicated classes(one per message) and the second one is by creating protocol enumerations.

Each mechanism has its pros and cons. Let's describe the two mechanisms using an example...

### Example Protocol

Imagine that you want to write a very simple message protocol that is going to be supported by a client and a server. This protocol has the following events:

- **USER REGISTER** <br>
This message is going to be sent by a client to request the server to register a given user. This is typically a _request_ message type.
- **USER REGISTERED** <br>
This message is sent from the server back to the client in response to a **USER REGISTER** request message to notify the client that the user has been registered ... or not! This is typically a _reply_ message.
- **USER UNREGISTER**
This message is going to be sent by a client to request the server to unregister a previously registered user. This is typically a _request_ message type.
- **USER UNREGISTERED** <br>
This message is sent from the server back to the client in response to a **USER UNREGISTER** request message to notify the client that the user has been registered ... or not! This is typically a _reply_ message.


### 1- Using classes

This mechanism supposes that for each message your protocol is going to support, you are going to create a dedicated message class per protocol event. In our example, we then have to create 4 message classes, that could look like this:

```java
	public final static class RegisterUser implements IMessageProtocol
	{
		/**
		 * Default serialization identifier.
		 */
		private static final long serialVersionUID = 1L;

		/**
		 * User name.
		 */
		private final String user;

		/**
		 * Creates a new message.
		 * <hr>
		 * @param user User name.
		 */
		public RegisterUser(String user)
		{
			this.user = user;
		}

		/**
		 * Returns the user name.
		 * <hr>
		 * @return User name.
		 */
		public final String getUser()
		{
			return user;
		}
	}

```

```java
	public final static class UserRegistered implements IMessageProtocol
	{
		/**
		 * Default serialization identifier.
		 */
		private static final long serialVersionUID = 1L;

		/**
		 * User name.
		 */
		private final String user;

		/**
		 * Creates a new message.
		 * <hr>
		 * @param user User name.
		 */
		public UserRegistered(String user)
		{
			this.user = user;
		}

		/**
		 * Returns the user name.
		 * <hr>
		 * @return User name.
		 */
		public final String getUser()
		{
			return user;
		}
	}

```

```java
```
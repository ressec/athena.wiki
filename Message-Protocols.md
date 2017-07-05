# Message Protocols

This topic is to describe and explain how you can write your own **message protocols** with the Heliosphere's Athena framework. There are two ways to do that, the first one is to create dedicated classes(one per message) and the second one is by creating protocol enumerations.

Each mechanism has its pros and cons. Let's describe the two mechanisms using an example...

## Example Protocol

Imagine that you want to write a very simple message protocol that is going to be supported by a client and a server. This protocol has the following events:

- **USER REGISTER** <br>
This message is going to be sent by a client to request the server to register a given user. This is typically a _request_ message type.
- **USER REGISTERED** <br>
This message is sent from the server back to the client in response to a **USER REGISTER** request message to notify the client that the user has been registered ... or not! This is typically a _reply_ message.
- **USER UNREGISTER**
This message is going to be sent by a client to request the server to unregister a previously registered user. This is typically a _request_ message type.
- **USER UNREGISTERED** <br>
This message is sent from the server back to the client in response to a **USER UNREGISTER** request message to notify the client that the user has been registered ... or not! This is typically a _reply_ message.


## 1- Message protocol using classes

This mechanism supposes that for each message your protocol is going to support, you are going to create a dedicated message class per protocol event. In our example, we then have to create 4 message classes, that could look like this:

```java
	public final static class RegisterUser implements Serializable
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
	public final static class UserRegistered implements Serializable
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
	public final static class UnregisterUser implements Serializable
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
		public UnregisterUser(String user)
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
	public final static class UserUnregistered implements Serializable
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
		public UserUnregistered(String user)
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

Then, to send and to handle those messages, you will have to do, in dedicated actor classes:

### Message Handling

```java
	@Override
	public Receive createReceive()
	{
		return receiveBuilder()
                                . . .
				.match(LobbyMessageProtocol.LobbyList.class, message -> handleLobbyList(message))
				.match(LobbyMessageProtocol.LobbyCreate.class, message -> handleLobbyCreate(message))
				.match(LobbyMessageProtocol.LobbyDelete.class, message -> handleLobbyDelete(message))
				.match(LobbyMessageProtocol.LobbyJoin.class, message -> handleLobbyJoin(message))
                                . . . 
				.build();
	}
```

### Message Sending

In this example, we both handle and send messages using our message classes.

```java
	private final void handleLobbyList(final LobbyMessageProtocol.LobbyList message)
	{
		if (message.getUser() == null || message.getUser().isEmpty())
		{
			getSender().tell(new Status.Failure(new LobbyException("User (name) cannot be null or empty!")), getSelf());
		}
		else if (clients.get(message.getUser()) == null)
		{
			getSender().tell(new Status.Failure(new LobbyException(String.format("User: %1s is not registered!", message.getUser()))), getSelf());
		}
		else
		{
			// Confirm the user has been registered.
			getSender().tell(new LobbyMessageProtocol.LobbyList(message.getUser(), new ArrayList<>(lobbies.keySet())), getSelf());
		}
	}
```

The advantages of this mechanism are that we have one message class per protocol event but the drawback is: If the protocol we want to create is big, then we will have to create a lot of message classes.

## 1- Message protocol using enumerations

This mechanism supposes that for we use only one message class for all events of the message protocol.

Sure! Below are the detailed pages you can use for your GitHub wiki for the Discord bot.

---

### **Home**

---

#### Welcome to the [Bot Name] Wiki!

**[Bot Name]** is a feature-rich Discord bot designed to enhance user interactions with intro songs and custom music features. Whether you're managing user-uploaded files, handling music URLs, or setting personalized intro songs, this bot is built to make the process simple and fun.

---

### Features:
- **Intro Song Management**: Handle YouTube URLs, file uploads, and custom volume levels for user intro songs.
- **Event Handling**: Uses an EventWaiter pattern to efficiently manage user inputs and responses.
- **Custom Logging**: Integrated logging with contextual information (Guild, User) for improved debugging.
- **Commands**: Intuitive command interface to manage your settings, intro songs, and more.

[Start Here](Getting-Started) to get the bot up and running on your server!

---

### **Getting Started**

---

#### Prerequisites:
- **Java 17+**
- **Kotlin**
- **JDA 5.x.x**
- **PostgreSQL**
  
#### Installation:
1. **Invite the Bot**: [Link] to invite the bot to your server.
2. **Clone the Repository**:
   ```bash
   git clone https://github.com/username/repository.git
   cd repository
   ```
3. **Configuration**:
   Set up your `application.properties`:
   ```properties
   token=YOUR_BOT_TOKEN
   database_url=jdbc:postgresql://localhost:5432/yourdb
   logging.level.org.springframework=INFO
   ```
4. **Run the Bot**:
   ```bash
   ./gradlew bootRun
   ```

You should now see the bot running and active on your server!

---

### **Commands**

---

#### Command List:

| Command       | Description                                  | Example Usage                              |
| ------------- | -------------------------------------------- | ------------------------------------------ |
| `setintro`    | Sets a user's intro song (URL/file + volume) | `/setintro [YouTube URL] [volume (0-100)]` |
| `viewintro`   | Shows your current intro song                | `/viewintro`                               |
| `deleteintro` | Removes your current intro song              | `/deleteintro`                             |

#### **Command: `setintro`**

Sets an intro song for a user.

**Usage**:  
```bash
/setintro [YouTube URL] [volume (optional)]
```

- **URL**: The YouTube link or upload an audio file.
- **Volume**: Volume level for the intro (0-100). Defaults to 90 if not provided.

#### **Command: `viewintro`**

View your currently set intro song.

**Usage**:  
```bash
/viewintro
```

---

### **Features**

---

#### **Intro Song Management**

- **URL Support**: Provide a YouTube URL or another music link.
- **File Upload**: Upload a music file directly into the Discord chat.
- **Volume Control**: Optionally set a volume between 0 and 100 when configuring your intro.

#### **EventWaiter Pattern**

The bot leverages an EventWaiter pattern to manage user inputs and responses seamlessly. This ensures that responses are timed correctly and users are properly prompted when necessary.

For example, when setting an intro song, the bot will wait for the user's response (URL or file upload) and store the information accordingly.

#### **Custom Logging**

The bot includes a logging system that adds contextual information (like Guild or User) for each log line. This helps during debugging, giving insight into where and when each event occurs.

Logging is managed through `DiscordLogger`, injecting useful details such as:
- **Guild name and ID**
- **User who triggered the event**

---

### **Technical Details**

---

#### **Bot Architecture**
- **Kotlin-based**: The bot is built using Kotlin with the JDA library to interact with the Discord API.
- **Spring Boot Integration**: This bot uses Spring Boot for dependency injection and bean management.
- **PostgreSQL**: All user data, including `MusicDto`, is persisted in a PostgreSQL database.

#### **Database**

The bot stores user intro songs using a `MusicDto` table, where each row represents a user's intro song, associated with the user and guild. Ensure you have PostgreSQL running before starting the bot.

- `id`: Primary key
- `userId`: Discord User ID
- `guildId`: Discord Guild ID
- `fileName`: The file name of the uploaded file or the URL string
- `volume`: Volume level of the intro

#### **Testing**

Unit testing is done using `MockK` for mocking interactions. You can run tests using the following:

```bash
./gradlew test
```

---

### **Contribution Guide**

---

#### How to Contribute:
We welcome contributions to improve the bot! Here’s how to get started:

1. **Fork the repository**.
2. **Create a branch** for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and ensure tests pass.
4. **Open a Pull Request**.

#### Coding Style:
- **Kotlin** conventions (Idiomatic Kotlin, concise null safety checks).
- Keep methods concise and well-documented.

#### Branching Strategy:
- **Main**: Production-ready code.
- **Develop**: Features under active development.
- **Feature branches**: For individual features or fixes.

---

### **FAQ**

---

**Q**: How do I change the intro song?  
**A**: Use the `/setintro [YouTube URL] [volume]` command.

**Q**: What if I forget to set a volume?  
**A**: The bot will default to 90% volume if none is specified.

---

### **Changelog**

---

#### Version History:
  
---

### **License**

---

This bot is licensed under the [MIT License](https://opensource.org/licenses/MIT).

---

This setup should help document your bot’s functionality, guide users through commands, and encourage contributions!
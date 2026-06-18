# Task Management and Data Pipeline System
A comprehensive task management system and data pipeline framework, showcasing a blend of programming languages, frameworks, and design principles.

## Project Description
This project encompasses a multi-faceted approach to task management and data processing, integrating Java, Python, C, and JavaScript to create a robust and scalable system. The task management component utilizes Java's object-oriented capabilities and concurrency features to manage tasks efficiently. The data pipeline module, built with Python, simulates an ETL (Extract, Transform, Load) process, generating mock sales data and aggregating metrics. Additionally, a Node.js server provides a RESTful API for user management, demonstrating a complete web API implementation.

## Tech Stack
* **Programming Languages:** Java, Python, C, JavaScript
* **Frameworks/Libraries:** Java Util, Java Time, Python Logging, Node.js HTTP, Node.js URL
* **Data Storage:** In-Memory Database (Node.js)

## Directory Structure
```markdown
.
├── TaskManagementSystem.java
├── StringProcessor.cpp
├── data_pipeline.py
├── file_io.c
├── main.c
├── item.h
├── server.js
├── .gitignore
├── inventory.h
├── file_io.h
├── Makefile
├── utils.c
├── utils.h
├── item.c
└── inventory.c
```

## Installation and Startup
1. Clone the repository: `git clone https://github.com/your-repo/TaskManagementSystem.git`
2. Navigate to the project directory: `cd TaskManagementSystem`
3. Compile Java files: `javac TaskManagementSystem.java`
4. Compile C files: `gcc -o main main.c file_io.c utils.c item.c inventory.c`
5. Run the Java task management system: `java TaskManagementSystem`
6. Run the Python data pipeline: `python data_pipeline.py`
7. Start the Node.js server: `node server.js`

## Usage and API Examples
### Task Management System (Java)
* Create a new task: `Task task = new Task(1, "Example Task", "This is an example task", TaskPriority.MEDIUM);`
* Update task status: `task.setStatus(TaskStatus.IN_PROGRESS);`

### Data Pipeline (Python)
* Generate mock sales data: `pipeline = DataPipeline(); pipeline.generate_data();`
* Process and aggregate data: `pipeline.process_data();`

### Node.js Server
* Get all users: `GET /users`
* Get user by ID: `GET /users/:id`
* Create a new user: `POST /users` with JSON payload `{ "name": "John Doe", "role": "Admin" }`

## Contributing
Contributions are welcome and encouraged. To contribute, please:
1. Fork the repository
2. Create a new branch for your feature or bug fix
3. Submit a pull request with a clear description of your changes

## License
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
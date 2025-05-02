# **Schedule Organizer**

## **1. Introduction**

The **Schedule Organizer** is a tool designed to help users manage their time efficiently. It uses a graphical interface (Tkinter) to allow the input of tasks, free hours, and generate an optimized schedule based on task priority.

## **2. Developer Documentation**

**2.1. Project Structure**

- **Organizador_tareas.py**: Contains the main logic of the program, including the graphical interface and the schedule generation algorithm.
- **README.md**: Provides a general description of the project, usage instructions, and examples.
- **Contributing.md**: Guide for contributing to the project, including ideas for enhancements.
- **archivo_preguntas.md**: Document detailing key questions about the design, implementation, and possible improvements of the project.

**2.2. Requirements**

- **Python 3.7 or higher.**
- **Tkinter**: Included in most Python distributions.
- **Heapq**: Standard Python library for handling priority queues.

**2.3. Environment Setup**

1. Clone the repository:
    ```bash
    git clone https://github.com/your_user/Organizador_planes.git
    cd Organizador_planes
    ```

2. Install the necessary dependencies:

- Tkinter is already included in most Python distributions.

3. Run the program:

    ```bash
    python Organizador_tareas.py
    ```

**2.4. Code Structure**

- **Main Classes:**
    - `HorarioApp`: Manages the graphical interface and user interaction.
- **Main Functions:**
    - `crear_horario(tareas, horas_libres)`: Algorithm that generates the optimized schedule.
- **Data Structures:**
    - `self.tareas`: List of tuples `(name, importance, duration)`.
    - `self.horas_libres`: Dictionary with days as keys and lists of hours as values.

**2.5. Code Style**

- Follow **PEP 8** conventions.
- Document functions and classes with docstrings.
- Use descriptive variable names.

## **3. Future Ideas**

- **Persistent storage:** Save schedules in JSON or SQLite.
- **Integration with external calendars:** Synchronization with Google Calendar.
- **Mobile application:** Extend functionality to mobile devices.
- **Data analysis:** Generate statistics on time usage.

## **4. Code of Conduct**

- Be respectful and professional in your interactions.
- Foster an inclusive and collaborative environment.

Thank you for your interest in the project!
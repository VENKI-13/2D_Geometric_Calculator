Instructions for Building, Setting Up, and Running

This project is a Python-based 2D Geometric Calculator and does not require any external libraries. Ensure Python 3.8 or higher is installed, navigate to the project directory, and run the application using python3 2D_Geometric_Calculator.py. The program starts an interactive REPL where users can define geometric shapes, perform calculations, and evaluate numeric expressions. Type exit to quit the application.

High-Level Design

The application follows an object-oriented design where each geometric shape is implemented as a separate class (Point, Line, Rectangle, and Circle). A custom square-root function is implemented using the Newton–Raphson method to avoid math libraries. The REPL processes user input using exec() for assignments and eval() for expressions, enabling dynamic object creation and query evaluation.

Assumptions and Known Issues

Rectangles are assumed to be axis-aligned and positioned at the origin. Distances between shapes are defined as minimum distances, with simplified approximations for some shape combinations. The union of shapes assumes no overlap. Intersection calculations, 3D shapes, and automated unit tests are not implemented.

Challenges Faced

Key challenges included designing a REPL that correctly handles assignments and expressions, implementing mathematical operations without external libraries, and balancing correctness with simplicity in geometric distance calculations.

Additional Notes

The project is maintained in a Git repository with logical commits and clear documentation. The modular design allows for easy future enhancements such as intersection logic, 3D geometry support, and unit testing.


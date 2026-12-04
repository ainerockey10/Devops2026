# Question 1

Write the Docker commands needed to:

- Build an image named results-app:1.0 from a Dockerfile in the current directory.

- List all Docker images on the machine.

- Run a container from results-app:1.0 in detached mode, mapping host port 5000 to container port 5000.

- Stop and then remove that running container.

# Question 2

The Kabale University Software Engineering Unit has built a small web application backend and wants it containerised. Write a Dockerfile that:

- uses an appropriate official base image;

- sets a working directory;

- copies the application's source code and dependency file into the image;

- installs the dependencies;

- exposes port 8080; and

- defines the command used to start the application.

# Question 3

a\) The Result Management System being built for Kabale University needs two containers: one running the web application and one running a MySQL database. Write a docker-compose.yml file that:

- defines both services;

- sets an environment variable for the database root password;

- maps the web service to host port 80; and

- ensures the web service starts only after the database service.

b\) Explain the purpose of a Docker volume, and describe why the database service in this setup should use one.

# Question 4

Write a GitHub Actions workflow file (.github/workflows/ci.yml) that:

- triggers on a push to the repository;

- checks out the code;

- sets up the correct language runtime;

- installs dependencies; and

- runs the test command.

# NexaSphere · Employee directory

A React interface for managing employees and their department assignments. The browser calls separate Spring Boot resources for [employees](nexasphere-backend/src/main/java/com/nexasphere/controller/EmployeeController.java) and [departments](nexasphere-backend/src/main/java/com/nexasphere/controller/DepartmentController.java).

## Start locally

1. Create a dedicated empty MySQL database and a development user. Hibernate updates the schema at startup, so use an isolated database.
2. Set `DB_URL` to the JDBC URL, for example `jdbc:mysql://localhost:3306/nexasphere`. Provide `DB_USERNAME` and `DB_PASSWORD` through the process environment. Keep credentials out of version control.
3. With JDK 25 installed, open `nexasphere-backend` and run `sh mvnw spring-boot:run` or `mvnw.cmd spring-boot:run` on Windows.
4. In another terminal open `nexasphere-frontend` and run `npm ci` then `npm run dev`. The default API base is `http://localhost:8080/api`. Set `VITE_API_URL` before starting Vite to change it.

## Check the workflow

Use sample data only. Confirm that `GET /api/departments` returns a department before creating an employee. The [React form](nexasphere-frontend/src/App.jsx) sends the selected department ID as a query parameter when saving. Edit the employee, refresh the directory and check that the department still matches.

Run `sh mvnw test` against a test database and `npm run build` in the frontend before publishing.

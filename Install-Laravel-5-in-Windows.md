**Step 1:** Install Dependencies.

> NOTE: You can skip this step if you already have these in your system.

**a.**	Download and Install [Xampp](https://www.apachefriends.org/download.html)

**b.**	Download and Install [Composer](https://getcomposer.org/download/)


**Step 2:** Install Laravel

**a.**	Open Command Prompt

**b.**	Go to the path where xampp is located, then navigate to htdocs

Example: _C:\xampp\htdocs_

**c.**	Run command composer create-project `laravel/laravel laravel “5.1.*”` to install it.

**d.**	It then creates a folder named Laravel inside the htdocs with the following files inside:

 
**e.**	Start apache and mysql in xampp control panel

**f.**	In the Command Prompt, go to the path where Laravel is installed.

Example: _C:\xampp\htdocs\laravel_

- Serve Laravel by running the command `php artisan serve`
  - By default, Laravel runs on port 8000, however, you might encounter an error when the port is already used as shown in the screenshot below.

- In the meantime, you can check if Laravel is working by manually specifying the port.
  - Example: _php artisan serve --port=8080_
  - You should be able to see this output when you access http://localhost:8080/

 

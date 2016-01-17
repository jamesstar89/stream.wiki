1. Git clone bring down the Stream software
2. Set up an empty database in MySQL
3. npm install and bower install all dependencies
4. Set up an environment configuration file
5. Run php artisan key:generate
5. Run gulp at the root
6. Run php artisan serve
7. Run new migration, browse to http://localhost:8000/stream/reset/reset123

After migration is complete, open routes.php and comment out the 'reset' route.
To migrate from an existing Chartjs package you can follow these steps:

1. Remove the existing package.

`composer remove fxcosta/laravel-chartjs`

2. Remove the ChartJS Provider reference from your config/app.php (if any).

3. Install the new package:

`composer require icehouse-ventures/laravel-chartjs`

4. Publish config 

5. Optional: Remove whatever delivery method was in use (CDN, npm, etc) and set up new delivery method according to normal installation instructions.
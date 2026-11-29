## What is RoadFlow
RoadFlow is a software that identifies vehicles on public roads using the YOLO AI-model for object-identification. The detections, original and altered image along with related metadata & statistics are stored on a local SQL database. These statistics are used to visualise congestion & traffic intensity on roads over time in a map/heatmap. RoadFlow is intended to be used as a situational-awarness prototype for authorities or companies.

<br>
<br>

![RoadFlow DEMO](docs/roadflowDEMO.gif)



<br>

## Features
* Vehicle detection with YOLO model
* Analyze current traffic intensity
* Analyze traffic intensity over time
* Get near real-time data on traffic congestion
* Heatmap for easy visualization
* All cameras can easily be changed from one simple .txt file
* Distinguishes missing data from low traffic
* Logging and visualization of missing data
* Instantly updating webpage when changing timeframes/dates
* Separate --flags/commands for setup, image collection and webpage
<br>

## Tech Stack
* Python: Backend for pipelines and data-processing
* JavaScript: Front-end logic for the map & pop-ups
* Flask: Webserver & JSON endpoints
* Ultralytics YOLO: Computer vision & vehicle detection (AI model)
* MySQL: The relational DB used to store data & calculated stats from image analysis
* Requests: Fetching images & camera data from Trafikverket's open API
* Leaflet: Interactive map and heatmap
* ApexCharts: Powers the hourly charts for each camera
* OpenCV: Encodes and compresses analyzed images


<br>

---

<br>

# User manual
### This software is tested on Python 3.13
Make sure to always run the software from the project-root folder for it to work as intended.

<br>

### Before installation, make sure that the following is installed on your pc.
- Python 3.13 or newer
- MySQL Server
- MySQL Workbench

<br>

### Foundations of the software
This software is semi-automatic. Meaning, that all cameras the end-user wants to fetch images from is entered once in the file `selected_cameras.txt`.
<br><br>
Those selected cameras are then matched against the "real" cameras from trafikverket, to get their unique IDs. Therefore it's crucial to follow **Step 1** under `Run software` later down in this document.
<br><br>
After the setup has completed and the message `Successful setup` appears in the terminal, the software is ran using the flag `--pipeline`. This will run the image_collecting and analyzing.
<br><br>
When there are "enough" images & data collected the webpage beacomes useful to visualize the data collected. The webpage is ran using `python main.py`. 

<br><br>
### Software settings
The fixed cadence for polling images from trafikverket is set to `180 seconds`. This is enforced by storing the start-time of each image-polling iteration and calculating a total-time that the latest iteration took. For example, if one iteration of image-polling took 110 seconds, the software will sleep for 70 seconds before starting a new iteration. If an iteration took longer than 180 sec, the software will not sleep but instead directly run a new iteration.

The logic that controls the heatmap-coloring is found in the `time_slider.js` file. And is decided by avg_vehicles in a 15-min time-period of the global-slider. `lowIntensity` describes the threshold for low-traffic and is set to 3.5. `mediumIntensity` is set to 7.5, and everything over 7.5 is seen as high-intensity.

If the `avg_vehicles` == null, the function that actually changes the colors will clearly distinguish missing data from low-intensity by making the area around the camera grey and also changing the camera icon.




<br>


# Windows installation:

### 1. Clone the repo
- Use the standard github clone command, (`git clone <repo-url>`), to clone the software.

### 2. Create a virtual environment (venv)
- `python -m venv .venv`

### 3. Activate the virtual environment (venv)
- Using the same terminal, run the command `.venv\Scripts\activate`

### 4. Install all the necessary packages & dependencies
- Using the same terminal, run the command `pip install -r requirements.txt`

### 5. Create a database with mysql-workbench
- Open MySQL Workbench and create a new connection.
- Double-click the connection to open it.
- Go to `File` -> `Open SQL script...` and select `setup_query.sql`, found in `DB_config` folder.
- Click the lightning bolt (Execute) to run the whole setup sql file. This will create all tables needed.

### 6. Change the .env.dummy
- Inside the project folder you'll find a file called `.env.dummy`. Please change the name of the file to `.env`. 
- Fill in your corresponding credentials for: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `trafikverket_api_key`. <br> 
- Make sure that `DB_PORT` is numeric and don't change the `DB_NAME`.

### 7. Add your Carto Basemaps API key to get a working map
- Go to [carto.com/basemaps/apikey](https://carto.com/basemaps/apikey)
- Fill in your information and create an account
- Get an API key & copy it
- In your preferred code editor go to the file -> 'webpage/static/leaf_map.js'
- At top you will paste your API key as a string

### 8. Done 
- Now the installation part is done, check running section to see how to run the software.

### **The above steps are very crucial. Follow them to the point!**
<br><br>


# Run the software:

### 1. First time you start the software
- Run main with this flag `python main.py --setup`, this will create everything needed to run the software later.

### 2. Start collecting images, analyzing & inserting to DB
- Start main with the flag `python main.py --pipeline`, this will make the software fetch images, analyze them, create folders on the hard-drive and insert data to the DB. Let this run for a few minutes.
- After a few minutes you'll have a couple new sub-folders in image_storage. Every image is saved with its corresponding analyzed image. If you then query the database there will be some data shown as well.

### Normal software-run
- Run main without any flag `python main.py`, this will start the application's webpage.
- In the terminal, a localhost link will be displayed. Open that link in a browser.
- You'll now see a clickable-map with markers on it for each camera.
- The webpage uses a global 24-hour slider with a date-select. Use that to select a timeframe, each timeframe is set to 15 min. So if 15:00 is selected, the timeframe is 15:00 -> 15:15
- If you click on a camera-icon on the map, that camera's last images for the whole-collection window along with some data for that camera is displayed under the map.
- If the time-slider is used and a camera is clicked a pop-up will appear that shows that camera's latest image in the selected time-frame along with some data for that time-frame.
- *If the pipeline is already running you can open a second terminal, activate the venv and run the webpage at the same time*


<br>

## Software Limits
* Time of day: The AI model has a hard time detecting vehicles when it's dark outside. Therefore the map will show 'low traffic' on dark-hours
* Data is stored and calculated by vehicles/image and not by the flow of traffic
* Each image is fetched from Trafikverket with a cadence of three minutes. That means that sudden stops in the traffic flow can be missed by the software

## Credits / License
* Camera data and images: Trafikverket's open API
* Map & tiles: CARTO / OpenStreetMap contributors
* Object detection/Computer vision: Ultralytics YOLO (AGPL-3.0)

<br>

*This project is licensed under the AGPL-3.0 License, see [LICENSE](LICENSE)*

# My Data Analysis final  project.

#  E-learning platform Database.



# 📗 Table of Contents

* [📖 About the Project](#about-project)
  * [🛠 Built With](#built-with)
  * [Key Features](#key-features)
  *  [💻 Getting Started](#getting-started)
  * [Prerequisites](#prerequisites)
  * [Setup](#setup)
  * [Usage](#usage)
  * [Connecting from Posit to Supabase](#posit-supabase-connection)
* [💾 Schema SQL](#schema-sql)
* [📊 R Data Analysis](#r-data-analysis)
* [📖 Data Dictionary](#data-dictionary)
* [👥 Authors](#authors)
* [🔭 Future Features](#future-features)
* [🤝…

 ## 📖 My E-learning platform database <a name="about-project"></a>
This project models an e-learning platform's backend database. It focuses on students, courses, and course enrollments, enabling core functionalities like course tracking and student engagement tracking. Additionally, we demonstrate R-based data analysis of student activity and course popularity.


supabase-db-with-react-project
React Logo     Supabase Logo

## 🚀 Getting Started <a name="getting-started"></a>
Prerequisites
Supabase account

## Posit / RStudio

## R packages: DBI, dplyr, ggplot2

## Setup
Clone the repository:

1. Clone this repo (or copy files into a new folder):
   ```bash
   git clone https://github.com/YOUR_USERNAME/supabase-react-auth.git
   cd supabase-react-auth
Install dependencies:

npm install
Add your Supabase project URL + anon key in:

src/supabaseClient.js
Run the app:

npm start
🛠 Features
Sign up new users
Log in with email + password
Log out
Session tracking repo layout:


## 🛠 Built With <a name="built-with"></a>
Tech Stack
<details>   <summary>Database & Hosting</summary>   <ul>     <li><a href="">Supabase (PostgreSQL)</a> – backend database for tables, data storage, and queries</li>   </ul> </details>

<details>   <summary>SQL Queries</summary>   <ul>     <li>Database schema creation, data insertion, and example queries</li>   </ul> </details>

<details>   <summary>R Data Analysis</summary>   <ul>     <li><a href="">Posit / RStudio</a> for connecting to Supabase and performing exploratory data analysis (EDA)</li>     <li>Libraries: DBI, dplyr, ggplot2 for querying and visualization</li>   </ul> </details>

## Key Features <a name="key-features"></a>
Students can enroll in multiple courses and track progress.

SQL queries for analyzing top courses and active students.

R-based visualizations for course popularity and student activity.

<p align="right"><a href="#about-project">back to top</a></


<p align="right"><a href="#about-project">back to top</a></p>

## 💻 Getting Started <a name="getting-started"></a>
Prerequisites
Supabase account

## Posit / RStudio

## R packages: DBI, dplyr, ggplot2

## Setup
Clone the repository:

## Usage
Open Supabase and create a new project.

Access the SQL editor and execute schema.sql to create tables and insert sample data:

A quick taste of how R posit code would look like:

Outcome upon running the code

Connecting from Posit to Supabase <a name="posit-supabase-connection"></a>
Install required R packages:

Create a connect_db.R file:

Use this connection in R scripts:

Outcome after establishing conne

## 💾 Must Have Schema SQL <a name="schema-sql"></a>
<details>   <summary>Click to expand the full schema.sql that you must run in supabase before you create a conection to posit studi</summary>

</details>

<p align="right"><a href="#about-project">back to top</a></p>

## 📊 R Data Analysis <a name="r-data-analysis"></a>


![Screenshot_2025-10-29-23-32-43-605_com whatsapp-edit](https://github.com/user-attachments/assets/95d2cb47-7316-43c2-8201-4bbe503d2c68)


![Screenshot_2025-10-29-23-20-31-665_com android chrome](https://github.com/user-attachments/assets/a1e002cd-b32a-46b6-99e0-665e10982414)


![Screenshot_2025-10-29-16-05-14-729_com android chrome](https://github.com/user-attachments/assets/57f8c60d-7593-44e1-abb1-8a60296e6836)


## 📖 Data Dictionary <a name="data-dictionary"></a>
 📖 Full Data Dictionary: [Check it here](https://github.com/SILYVIA -ONGWAE/Data-Tools/blob/test_branch/data_dictionary.md)

<p align="right"><a href="#about-project">back to top</a></p>

## 👥 Authors <a name="authors"></a>
👤 Silyvia Ongwae

GitHub:

<p align="right"><a href="#about-project">back to top</a></p>

## 🔭 Future Features <a name="future-features"></a>
Advanced analytics, such as course completion rates and student progress tracking.

<p align="right"><a href="#about-project">back to top</a></p>

## 🤝 Contributing <a name="contributing"></a>
Contributions, issues, and feature requests are welcome. Open an issue or submit a pull request.

<p align="right"><a href="#about-project">back to top</a></p>

## ⭐️ Show your support <a name="support"></a>
If you like this project, give it a ⭐️ on GitHub!

<p align="right"><a href="#about-project">back to top</a></p>

## 🙏 Acknowledgements <a name="acknowledgements"></a>
for PostgreSQL hosting and testing  

Connect Documentation   

<p align="right"><a href="#about-project">back to top</a></p>

## ❓ FAQ <a name="faq"></a>
1. How do I run this project in Posit?   Open the repository in Posit (RStudio), install dependencies, and run the R scripts step by step.   Make sure your Supabase credentials are set correctly in connect_db.R.

2. What dependencies are needed?   Install the following R packages:  

3. Can I use MySQL or other databases?  
❌ No. This project connects only to Supabase (PostgreSQL) for consistency and compatibility with R and Posit.

4. How do I connect Posit to Supabase?  
Use the DBI and RPostgres packages along with your Supabase credentials found in:   Supabase → Project Settings → Database → Connection Info  

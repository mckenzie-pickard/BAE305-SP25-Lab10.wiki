Welcome to the BAE305-SP25-Lab10 wiki!
# Lab Report for Lab 10 of BAE 305 Spring 2025
# Lab 10: Python
* By: McKenzie Pickard
* 23 April 2025

# Summary
This lab focuses on developing software to efficiently query a water quality database using Python and an LLM AI. The primary objective is to create user-friendly code that can accurately locate specific information within the database, clean the data, and present the results. Students will utilize the pandas library in Python to access and manipulate the data, while Streamlit will be used to develop a web-based application. The expected outcome is a fully functional Streamlit app that enables users to search for a specified contaminant, filter results by value and date, and visualize the data on both a map and as a time-series trend.

## Materials
* Computer with internet access
* Python compiler and IDE like Anaconda Cloud or Google Colab

# Assembly Procedure
### Part 1: Map It
* Download the file station.csv and open it with Excel to examine what it contains. Make sure to look at the headers and what information is available in the database.
* If you're using some sort of cloud service, you have to upload the files to the cloud environment.
* Use your preferred LLM Ai (ChatGPT, Gemini, etc.) to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. 
* Using the same LLM Ai, create a map that pinpoints the location of every station in the database.
* If you run into any issues with the code, you can use your preferred LLM Ai to fixe these issues.

### Part 2: What's Trending
* Repeat the first 2 steps from Part 1 for the file narrowresult.csv.
* Use your preferred LLM Ai to generate a Python function that accesses the database, filters
for a desired water quality characteristic, and plots the results. Each site should be
represented as a separate line with a different color, where the Y-axis represents the
measured values and the X-axis represents time. 
* Use the same LLM Ai to modify the code to where you can ask for 2 characteristics at the same time. 
* To help with neatness, have one Y-value for one characteristic on the left while the other one on the right to where it makes it easier to read both of them at the same time. 

### Part 3
* Open your Github account and leave the tab open. Then go to streamlit.io and click the Free link on the top right corner of the site to access the sign-in page. Sign in with your GitHub as this will make it easier to work on. 
* Authorize Streamlit Community Cloud to access your GitHub account and verify your email account. Authorize Streamlit's access again and finish setting up your account. 
* Switch to the tab of your GitHub account and create a new public repository to store your app code. 
* Within the main branch, add/create a new empty file named streamlit_app.py and then commit the changes.
* In the Streamlit portal, click on "Create App" in the top right corner and select "Deploy a public app from GitHub".
* In the repository field, select or type the name of the Repository created for your app. Choose the main branch and select the file you just created as the Main file path. 
* Modify the App URL Field name. Make sure the URL is something easy to remember. 
* Click "Deploy" and you will get a blank page after it finishes creating the app. Double check that the URL title is the same one you modified. 
* Click the pencil icon, which is the edit button, and wait for the GitHub Codespaces environment to be created. 
* Use the same preferred LLM Ai from the last 2 parts to help you generate the app for Streamlit and copy paste the result under the streamlit_app.py file in your GitHub. As soon as the new code it typed and confirmed in, you can run the app to see if it worked. 
* In the codespace, you'll be able to use the simple browser window to test your app. 
* You will have to install the libraries you want to use every time you open this codespaces environment. 
* You can use the LLM Ai from before to troubleshoot any issues you run into while modifying the app. 
* After testing the app, add a file "requirements.txt" to your repository. In the file, make a list of the libraries you need to install. Type each library in a separate line, save it, write a comment/message, and then commit the file. It won't go through without the message. 

## Test Procedures
* Make sure when uploading the files into the streamlit app website that the files are the exact ones "station.csv" and "narrowresult.csv" and not a copy of them.
* In your requirements.txt file, format the library installations separately, one installation in each line. 
~~~~
streamlit
folium
streamlit-folium
matplotlib
pandas
~~~~
* When troubleshooting the app, use the codespace from the streamlit to make it easier to edit.

# Results

Prompt 1

|  Goal  | Extract unique water quality measurement site names and their location info from a CSV file |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Using the spreadsheet provided, generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. |

Prompt 2

|  Goal  | Create a map that pinpoints the location of every monitoring station listed in a dataset |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Create a map that pinpoints the location of every station in the database using the spreadsheet provided. |

Prompt 3

|  Goal  | Generate a function that extracts and displays unique water quality measurement sites from the station.csv file. |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Using the spreadsheet station.csv, use your preferred LLM AI to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. |

Prompt 4

|  Goal  | Generate a map that visually represents all station locations based on the station.csv file. |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Use your preferred LLM AI to create a map that pinpoints the location of every station in the database. |

Prompt 5

|  Goal  | Generate a function that filters for a specific water quality characteristic and plots its measurements over time per site. |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Using the narrowresults2.csv file: generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time. |

Prompt 6

|  Goal  | Extend the previous plotting function to allow comparison of two water quality characteristics in a single visualization. |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Ask the LLM AI to modify the code such that you can ask for two characteristics at the same time. |

Prompt 7

|  Goal  | List all available water quality characteristics present in the dataset. |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Identify characteristic names from the file. |

Prompt 8

|  Goal  |  Update the plotting function to display measurements for two characteristics on the same graph, with site-characteristic combinations as unique lines. |
| ----- | ----- |
| Model | GPT-4-turbo (ChatGPT) |
| Prompt | Modify the code such that you can ask for two characteristics at the same time using narrowresults2. |

Prompt 9

|  Goal  | Allow the user to input characteristics (1–2) and have the graph plot accordingly. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | using the code provided, change it to where it allows us to type a characteristic or 2 and have it plot a graph |

Prompt 10

|  Goal  | Find another way to prompt user input for characteristics. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | is there another way? |

Prompt 11

|  Goal  | Fix code to properly prompt user for input inside Jupyter Notebook. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | using the 2nd previous code, it isn't working |

Prompt 12

|  Goal  | Ensure that a prompt appears for user to input characteristics. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | its not giving me the prompt to type a characteristic |

Prompt 13

|  Goal  | Correct and finalize code for Jupyter Notebook usage with input. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | fix the previous code as if i were to input it into Jupyter notebook |

Prompt 14

|  Goal  | Add characteristic input prompt functionality to existing code |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | make the code to where the user is asked what characteristics 1-2 to put into the graph |

Prompt 15

|  Goal  | Ensure prompt actually appears and functions for user input. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | still not seeing the prompt |

Prompt 16

|  Goal  | Switch the X and Y axes in the graph from previous code. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | using the code I provided, switch the axis on the graph |

Prompt 17

|  Goal  | Keep date on X-axis and put each Y characteristic on opposite sides of graph. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | change the code to where the x axis is the date and the y axis has the measured values. each characteristic y value is on a separate side (left and right) |

Prompt 18

|  Goal  | Reduce the number of Y-axis tick values for better clarity. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | for the y values, use less values instead use broaded values so its less cluttered on the sides |

Prompt 19

|  Goal  | Develop a Streamlit app that allows uploading and filtering data with map and trends. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. I will provide the codes in a second |

Prompt 20

|  Goal  | Clarify what Python packages need to be installed for the app to work. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | in the code what do i need to install (ex. pip install folium) |

Prompt 21

|  Goal  | Fix undefined folium_static and plot_map errors. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | folium_static and plot_map are undefined |

Prompt 22

|  Goal  | Debug two issues: map not updating after characteristic selection and a type error. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | I am having two issues that I can see. First, The map is not updating after I select the characteristic. Second I got this error: TypeError: '<=' not supported between instances of 'str' and 'float' Can you help me debug? |

Prompt 23
|  Goal  | Fix the issue with map not updating and type error still persisting. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | still having the same issue |

Prompt 24

|  Goal  | Fix KeyError caused by pandas.Timestamp object. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | KeyError: <class 'pandas._libs.tslibs.timestamps.Timestamp'> this came from the code |

Prompt 25

|  Goal  | Resolve KeyError related to pandas._libs.tslibs.timestamps.Timestamp when running app. |
| ----- | ----- |
| Model | GPT-4 |
| Prompt | when running the app, i got the error KeyError: <class'pandas._libs.tslibs.timestamps.Timestamp'> |

### Part 1 Code
~~~~

# First, install the folium package
!pip install folium

# Now import the required libraries
import pandas as pd
import folium

def load_and_filter_sites(file_path):
    df = pd.read_csv(file_path, dtype=str)  # Read everything as string first

    # Convert lat/lon to numeric (may contain missing or invalid data)
    df['LatitudeMeasure'] = pd.to_numeric(df['LatitudeMeasure'], errors='coerce')
    df['LongitudeMeasure'] = pd.to_numeric(df['LongitudeMeasure'], errors='coerce')

    # Filter for water quality monitoring sites (optional: depends on your use case)
    # For now, we'll just remove duplicates by location name + lat/lon
    unique_sites = df.drop_duplicates(subset=['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure'])

    # Drop rows with missing coordinates
    unique_sites = unique_sites.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])

    return unique_sites

def plot_sites_on_map(sites_df):
    # Make sure the dataframe isn't empty
    if sites_df.empty:
        raise ValueError("No valid monitoring sites to plot.")

    # Center the map around the mean location
    m = folium.Map(
        location=[sites_df['LatitudeMeasure'].mean(), sites_df['LongitudeMeasure'].mean()],
        zoom_start=6
    )

    # Add markers for each site
    for _, row in sites_df.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=row['MonitoringLocationName']
        ).add_to(m)

    return m

# Example usage:
file_path = "station.csv"  # Update this to match your file name if needed
sites = load_and_filter_sites(file_path)
map_display = plot_sites_on_map(sites)
map_display

~~~~

### Part 2 Code
~~~~
import pandas as pd
import matplotlib.pyplot as plt

def plot_dual_characteristics(csv_path, characteristics):
    """
    Plots up to two water quality characteristics on the same graph with switched axes.
    Each line represents a site-characteristic pair.
    
    Parameters:
        csv_path (str): Path to the CSV file.
        characteristics (list): List with 1 or 2 characteristic names.
    """
    if not (1 <= len(characteristics) <= 2):
        raise ValueError("Please specify one or two characteristics.")

    df = pd.read_csv(csv_path)

    # Column name assumptions
    date_col = 'ActivityStartDate'
    site_col = 'MonitoringLocationIdentifier'
    value_col = 'ResultMeasureValue'
    char_col = 'CharacteristicName'

    # Convert dates
    df[date_col] = pd.to_datetime(df[date_col], errors='coerce')
    df = df.dropna(subset=[date_col, value_col, site_col, char_col])

    # Filter for desired characteristics
    df_filtered = df[df[char_col].isin(characteristics)]

    plt.figure(figsize=(12, 6))

    # Assign a color per site-characteristic pair
    for (site, char), group in df_filtered.groupby([site_col, char_col]):
        group_sorted = group.sort_values(date_col)
        label = f"{site} - {char}"
        plt.plot(group_sorted[value_col], group_sorted[date_col], label=label)

    plt.title("Water Quality Characteristics Over Time (Switched Axes)")
    plt.xlabel("Measured Value")
    plt.ylabel("Date")
    plt.legend(title="Site - Characteristic", bbox_to_anchor=(1.05, 1), loc="upper left")
    plt.grid(True)
    plt.tight_layout()
    plt.show()

# Example usage:
# plot_dual_characteristics('narrowresult.csv', ['pH', 'Turbidity'])

plot_dual_characteristics("narrowresult.csv", ["Mercury", "Nickel"])

~~~~

### Part 3
Repository Link for Part 3: https://github.com/mckenzie-pickard/BAE305-SP25-Lab10-PT3/tree/main
* The code for part 3 is in the repository link given under "streamlit_app.py". 

Website for App: https://lab10pt3-pickard.streamlit.app/ 

# Discussion
### Reviewing the Results
* Issues I had 

In Part 2, I initially believed that the code required an interactive component, which led me to explore various approaches for implementing the mapping functionality. As a result, several of the prompts reflect this exploratory process. However, after testing different methods, I ultimately decided to revert to my original approach, which is the one presented in the final results.

In Part 3, while working on the app, I encountered persistent issues with the second section of the code. Despite multiple troubleshooting attempts, I consistently ran into three recurring errors. These included a type-related issue with <class 'pandas._libs.tslibs.timestamps.Timestamp'>, as well as two KeyErrors: "['LatitudeMeasure', 'LongitudeMeasure'] not in index" and 'LatitudeMeasure'. After several iterations of debugging, I was unable to resolve the issues and chose to proceed without a complete solution for that section.

* Discussing the Results

Through this lab, we gained valuable insights into how the fusion of traditional programming techniques and modern AI tools can revolutionize data analysis, making it both more efficient and widely accessible. By analyzing substantial and often unstructured water quality data, we learned the fundamental importance of data cleaning and filtering in generating meaningful insights. The pandas library enabled us to pinpoint specific variables, identify trends, and transform raw data into practical information.

The integration of an LLM AI throughout the coding process was particularly impactful, accelerating the development and debugging of Python functions while offering insightful suggestions for code optimization. Furthermore, using Streamlit to develop a user-friendly interface highlighted the importance of democratizing technical tools for individuals without specialized knowledge. Overall, this lab effectively demonstrated the power of AI and web-based platforms to democratize data analysis and enhance the communication of scientific findings.


# Conclusion
This lab provided hands-on experience in integrating Python, AI, and web-based tools to address real-world data analysis challenges. Through the use of the pandas library, we developed essential skills in cleaning, filtering, and analyzing complex water quality datasets. By leveraging an LLM AI, we efficiently generated and refined Python functions to extract and visualize critical environmental data.

The culminating task of building a Streamlit web application not only reinforced our understanding of data manipulation and visualization but also introduced modern deployment techniques using GitHub and cloud-based development environments. This lab highlighted the growing importance of AI-assisted coding in data science workflows and demonstrated how user-friendly tools like Streamlit can bridge the gap between technical data analysis and accessible, public-facing applications.
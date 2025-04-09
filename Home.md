Welcome to the BAE305-SP25-Lab10 wiki!


|  Goal  | One sentence explanation of the goal of this attempt |
| ----- | ----- |
| Model | name and version of the used model |
| Prompt | Write the complete prompt |

|  Goal  | One sentence explanation of the goal of this attempt |
| ----- | ----- |
| Model | GPT-4-turbo |
| Prompt | Write the complete prompt |

### Part 1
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

### Part 2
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


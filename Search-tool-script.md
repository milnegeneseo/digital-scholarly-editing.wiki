Here's the script currently being used to transform a csv download from our [Google sheet for tracking image-text correspondences](https://docs.google.com/spreadsheets/d/1eJUlzPSLozEWouzyyDf4_t6W26OYMTDiJ0KhrHD5O3I/edit#gid=1938909689) to a csv suitable for uploading to the TablePress plugin running on the [Digital Thoreau website](https://digitalthoreau.org/manuscript-search-tool/).


```python
#!/usr/bin/env python
# coding: utf-8

# User is prompted for the name of a csv exported from our Google sheet. Script produces a new csv
# suitable for importing into a TablePress table. URLs are converted to linked text, some columns
# are dropped, and remaining columns are re-ordered. 

import time, pandas as pd

timestr = time.strftime("%Y-%m-%d_%H-%M") # we'll want to add a timestamp to the file we'll create below

print("Feed me a csv file, please. If the file isn't in the same directory as this script, provide the full path to the file:")

filename = input()

df = pd.read_csv(filename) # create dataframe from csv
df = df.loc[0:, ('Full size', 'Huntington', 'InVersion', 'InParSegs', 'Notes')] # we only want these columns, in this order
df['Full size'] = df['Full size'].str.replace(r'(https://cdm16003.contentdm.oclc.org/digital/iiif/p16003coll16/)(\d+)(/full/full/0/default.jpg)', r'<a href="\1\2\3" target="_blank">FS\2</a>') # create links from urls
df['Huntington'] = df['Huntington'].str.replace(r'(https://cdm16003.contentdm.oclc.org/digital/collection/p16003coll16/id/)(\d+)', r'<a href="\1\2" target="_blank">H\2</a>') # create links from urls
df.fillna('TBD', inplace=True) # we'd rather not have any empty cells
df['InParSegs'] = df['InParSegs'].str.replace(r'\n', r' ') # replace newline with space
df['InParSegs'] = df['InParSegs'].str.replace(r'\*', r'NiW') # replace * with NiW = Not in Walden
df['InParSegs'] = df['InParSegs'].str.strip() # trim leading and trailing space
df.rename(columns={'InVersion': 'In Versions', 'InParSegs': 'In Par Segs'}, inplace=True) # create friendlier names

df.to_csv('/Path/to/your/desired/location/table_' + timestr + '.csv', index=False) # write dataframe to csv
```
```python
from bs4 import BeautifulSoup
import requests
r = requests.get("https://www.immoweb.be/en/classified/flat-studio/for-sale/leuven/3000/9725336?searchId=61f3f4fb5c36d")
soup = BeautifulSoup(r.content,"lxml")

properties = {}

properties["price"] = soup.find("p", class_ = "classified__price").span.string
raw_tables = soup.find_all("table", attrs={"class": "classified-table"})

keywords_list = ["Neighbourhood or locality", "Price", "Bedrooms", "Living area", "Kitchen type", "Furnished", "Terrace surface", "Garden surface", "Surface of the plot", "Number of frontages", "Swimming pool", "Building condition"]
table = raw_tables[0]

# print(raw_tables)
for table in raw_tables:
    for row in table.tbody.find_all("tr"):
        head = row.th
        if head is None or head.string is None:
            pass
        else:
            clean_head = " ".join(row.th.string.split())
            data = row.td
            if data is None:
                properties[" ".join(row.th.string.split())] = None
            else:
                data_string = data.string
                if clean_head in keywords_list:
                    if data_string is None:
                        if clean_head in ["Living area", "Primary energy consumption"]:
                            for span in data("span"):
                                span.extract()
                            clean_data = " ".join(data.contents).split()[0]
                            properties[clean_head] = clean_data
                        elif clean_head == "Address":
                            pass
                        else:
                            properties[clean_head] = data.span.contents[0].split()[1]
                    else:
                        properties[" ".join(row.th.string.split())] = " ".join(data.string.split())
    
print(properties)
```
# London Airbnb Analysis

A Python analysis of Airbnb listings in London. It finds what drives the price of a listing: room type, area, number of guests and rating.

**Tools:** Python (Pandas, Matplotlib), Jupyter Notebook
**Data:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), London listings collected in June 2026 ([copy used here](https://github.com/batichotti/London-Airbnb-Analysis)). 92,638 listings; 60,938 after cleaning.

## Steps

1. Keep only the columns needed (`prepare_data.py`).
2. Clean the price: change text like "$1,250.00" into a number, and remove listings with no price or a price outside £10 to £1,000.
3. Compare prices by room type, area, number of guests and rating.
4. Draw a map of all listings by price.

All the code is in [`analysis.ipynb`](analysis.ipynb).

![Map of listings by price](Images/map.png)
![Most expensive areas](Images/most_expensive_areas.png)

## Key findings

- A whole home costs a median of **£235** per night, almost 3 times a private room (**£82**).
- **Westminster** (£327) and the **City of London** (£322) are the most expensive areas for a whole home. **Sutton** (£137) is the cheapest.
- The price rises with the number of guests: from **£109** for 1 guest to **£390** for 8 guests.
- Listings rated 4.8 to 5 cost a little more (£245) than listings rated under 4 (£215).

## How to run

```
pip install pandas matplotlib jupyter
jupyter notebook analysis.ipynb
```

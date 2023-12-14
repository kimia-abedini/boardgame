the Project of DataBase2 Prof. Gianmaria Silvello
University of Padova 2023-24 
Participates: 
    Kimia Abedini
    Seyedeh Sara Naziri Alhashem
This Project is about implementing the Board Game Ontology
WE downloaded the datasets from Kaggle website the dataset contains eight csv files
we also added some further data which are populated_data (json file) and Theme_data (json file) and subcategory_data(csv file). 
populated_data : a json file that contains the data about mechanic (Mechanic title , Mechanic description , Mechanic link)
Theme_data : a json file that contains the data about Themes (Theme title , Theme description , Theme link)
subcategory_data : a csv file that contains the data about subcategories (subcategory Id , subcategory title , subcategory description)
for finding these two json files we used the code which is in folder "more_use".
 

The Queries are about:
1) #Show users rating to different games, and sorted by their highly liked games (Rating >= 7)
    # Show users rating to different games, and sorted by their highly liked games (Rating >= 7)
    # Also in this query we calculate the avg_rank that given by each user, and returns if the difference between avg and rating is higgher than 3 => we can notice s/he really loves this game.
2) # v1: Returns the exact category of each boardgame with reagaring to find the minimum rank inside the chart of each maincategory it has.
   # v2-dynamic version: Returns the exact category of each boardgame with reagaring to find the minimum rank inside the chart of each maincategory it has.
   # Return the games which are in top 100 in more than one category.
3) ## Games are not good for children, we calculate the difference between the manufacturer suggested age and the community suggested, then if the diff is higher    than 5 => this game is not good for children and manufacturer should revised the age for the game.
4) # Return the mechanic details related to each game. As there is multiple mechanics per game, we Group Concat them and gave them output form to be suitable for web rendering.
5) # Returns average ratings of each game that published before 2000 
   # ASK if the avg ratings before 2000 is higher than the avg ratings after 2000 or not.
6) # Try to setup "SIMPLE" recomendation system for specific user based on the category s/he votes mostly, then returns the top games in that category among first 200, that s/he never vote for them.
# We go ahead for user "LurkingMeeple" in this Example
7) # Returns the Games with high differece between user's opinion. (StdDev >= 2)
8) # Returns the diff between the reported rating and rate calculate by the user rates. using abs function to absolute difference value.
9) # (exploring query) Returns the hardest game among the games -> top 100
10) # (exploring query) Returns the popular games, here the term "popular" means the games with (wanted + wished + owned >= 40.000)
    # Returns the mostly wanted games, here the term "mostly wanted" means the games with (wanted + wished >= owned && participate in the KickStarted program => we expect we don't have any popular game through here)
    # Our expection about query-complex is correct

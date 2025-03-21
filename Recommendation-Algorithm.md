# Recommendation Algorithm Specification

## Weather Filtering Stage

## Item Ranking Stage
This phase of the algorithm utilizes insights from the weather filtering stage to pull climate-appropriate garments from the database and then rank each of these garments by computing a score based on its attributes. The garment scores are computed in isolation for each type of clothing (e.g. Tops are ranked separately from shoes and do not influence the scores of shoes). Up to the top 5 garments of each type are sent to the item matching stage. These items are also unioned with a garment of each type that corresponds to any present precipitation, allowing some garments to bypass scoring constraints if they are necessary for the weather (e.g., ensuring that if it is raining, a raincoat is used to form outfits regardless of its score.)

The attributes on which we use to compute a score are an item's sub-type (e.g. if a Top is a hoodie, polo, t-shirt, etc.), its fit (loose, fitted, tight) and its intended occasion (formal, casual, etc.) 

## Item Matching Stage (Outfit Formation)
This is an MVP feature so documentation will be updated by the respective deadline. For the skeletal deadline the item matching stage simply pulls a top, bottom, and pair of shoes from the ranked items repeatedly without replacement util one of these garment types is empty. We ignore dresses and outerwear as the former requires a more complex item matching scheme and the latter involves layering, both of which we save for the MVP deadline.
# Recommendation Algorithm Specification

## Weather Filtering Stage

## Item Ranking Stage
This phase of the algorithm utilizes insights from the weather filtering stage to pull climate-appropriate garments from the database and then rank each of these garments by computing a score based on its attributes. The garment scores are computed in isolation for each type of clothing (e.g. Tops are ranked separately from shoes and do not influence the scores of shoes). The type of clothing refers to a broad categorization of a garment which can be either a Top, Bottom, Dress, Outerwear, or Shoes. Up to the top 5 garments of each type are sent to the item matching stage. These items are also unioned with a garment of each type that corresponds to any present precipitation, allowing some garments to bypass scoring constraints if they are necessary for the weather (e.g., ensuring that if it is raining, a raincoat is used to form outfits regardless of its score.)

The attributes we use to compute an item's score are its item's sub-type (e.g. if a Top is a hoodie, polo, t-shirt, etc.), its fit (loose, fitted, tight) and its intended occasion (formal, casual, etc.) Each one of these attributes receive the same weight of 1/3 where the final score normalized to 1. Within each attribute, the ranking stage computes the the percentage of times an attributes value was worn to asses its importance to the user. For example, if a the user has worn tops that are polos 40% of the time, then every Top that is a polo in a user's wardrobe will map to a value of 0.4 for its sub-type weight. This process recomputes the weights each time the algorithm is run so it will dynamically respond and update to changes in what the user has worn. We repeat this process for fit and occasion and then add the sub-type weight, the fit-weight, and occasion-weight (each divided by 3) together for each garment to compute its initial score.

The ranking stage also considers how recently a user has worn a garment and deducts from the score accordingly. If the garment was worn within the past 3 days, we multiply its initial score by 0.25 to penalize it. If an item was worn between 3 and 10 days ago, we multiply by 0.75. Finally, if the most recent wear was over 10 days ago, there is no penalty so the score is multiplied by 1. The purpose of the time deductions is to encourage turnover in the wardrobe and to recommend items that have been not been worn for some time.

Finally, after applying the time deductions, we add to the score a small randomization constant whose value is randomly generated between 0 and 0.05. The intent of this constant is two-fold: On app onset, the user may have loaded their wardrobe with clothes but has not worn anything yet. Therefore, the algorithm is unable to learn anything about the user's style preferences so it can do no better than a random shuffle for ranking which is what this constant accomplishes since the other components of the score will be 0. Secondly, if a subset of a type of garment have the same score, the randomization can sometimes shift which items are included in the "top five" such that on separate invocations of the recommend algorithm, it is possible that there are some different clothes recommended that still follow the user's style preference.

The following is a mathematical definition of how the score is computed in the ranking stage:





## Item Matching Stage (Outfit Formation)
This is an MVP feature so documentation will be updated by the respective deadline. For the skeletal deadline the item matching stage simply pulls a top, bottom, and pair of shoes from the ranked items repeatedly without replacement util one of these garment types is empty. We ignore dresses and outerwear as the former requires a more complex item matching scheme and the latter involves layering, both of which we save for the MVP deadline.
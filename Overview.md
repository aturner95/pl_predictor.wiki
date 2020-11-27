Created this code back in 2019 when working through Deep Learning with Python by Francois Chollet (Manning). This algorithm is basically a re-worked version of the Boston Housing Market example. The match-day data was obtained by hand (! Considered emailing some sports data company, but never got round to it) from the Premier League official site (e.g. https://www.premierleague.com/match/<matchday code>).

The model works by combining the match stats (source) and mapping them to the number of goals scored (target) for the home and away side. This comprised of 24 features, 12 features dedicated to the target team and 12 for the opposing team. The data for game week 23 is fairly small with only 460 rows, split into 370 training sets and 90 test sets.

The data then requires feature-wise normalization as the data consists of several data scales (integers, percentages, coefficients) and k-folds had to be introduced to try and pave over the small data-set.

I never got to finish the book as I spent more time on Java. As a result, the model is far from tuned and not too accurate. However whilst I still have it saved on my machine, I thought I may as well upload this project to Git.
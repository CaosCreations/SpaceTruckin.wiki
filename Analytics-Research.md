# Analytics initial ideas

* Bar graph(s) to display time series data, e.g. income on y, time on x
  * Use a 3D object (cube) to represent the bar. 
  * Update height of bar in real-time by adding a Vector3 to the transform of the bar each time a mission completes.
  * Generate new bar after certain amount of time has elapsed - depends on how the clock works in the game 

* Pie chart to show percentage of each mission/type of mission completed 

* Line graph to show predicted trends
  * Data points represented by spheres
  * xy coords for sphere's transform calculated from financial data 

* Analytics class in the codebehind stores state pertaining to finances

* Analytics tab could have key metrics computed from the data, in addition to the plots 
  * Income vs. outgoings (if contracts are implemented, i.e. if workers have to be paid periodically)
 
* Business feel & aesthetic - balance sheet, income statement, cash flow
  * Quarterly revenue, forecasting, financial dashboard  
  * Board room style - chart stand (easel) for displaying plots



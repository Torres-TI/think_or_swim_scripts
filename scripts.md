 ## Exponential Moving Average 65 periods
<p>Use the input length to change the number of bars you would like to calculate </p>

```` input price = close;
input length = 65;
input displace = 0;
def  AvgExp = ExpAverage(price[-displace], length);

plot output= (Close- AvgExp);
addlabel(yes, ASDollars( Close- AvgExp ));
output.assignValueColor(if output<=.50 and output>=-.50 then color.CYAN else if output>=1 and output<=5 then createcolor(0,215,0) else if output<=-1 and output>=-5 then createcolor(0,215,0) else createcolor(255,153,153)); 
````

## Spread Calculation

````
declare hide_on_daily;
def spread = close(priceType = PriceType.ASK) - close(priceType = PriceType.BID);
AddLabel(1,spread );
````

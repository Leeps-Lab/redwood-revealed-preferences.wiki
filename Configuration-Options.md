#Configuration Options

### Endowment, Price and Probability Options

- **Ex**: Number

    The X value of the subject's starting endowment.

- **Ey**: Number

    The Y value of the subject's starting endowment. 

- **Price**: Number

    The subject's starting price. The price determines the slope of the budget
    line. The equation of the budget line is:

    `(- price) = (y - Ey) / (x - Ex)`

- **ProbX**: Number

    Determines the probability that security X is chosen by the software random
    lotttery. This probability is shown on the axis labels in the interface.

- **useDefaultSelection**: Boolean

    If true, then the subject's default selection is their endowment. So if the
    subject presses the confirm button without selecting a point on the budget
    line, the initial endowment is the subject's final choice.

    If false, then the subject has no default selection. Then the confirm button
    cannot be pressed until the subject selects a point on the budget line.

### Tatonnement Options

- **epsilon**: Number

    The threshold value for determining when to stop the tatonnement process.

    If the sum of excess demands is less than or equal to `epsilon` for
    `roundsUnderEpsilon` (see below) consecutive rounds, then the tatonnement
    process stops and the period ends.

- **roundsUnderEpsilon**: Number

    The number of consecutive rounds that the sum of excess demands needs to be
    at least as low as epsilon in order for the tatonnement process to stop.

- **expectedExcess**: Number

    The expected excess demand. Used as a parameter to the tatonnement price
    adjustment algorithm.

- **priceLowerBound**: Number

    The lower bound on the tatonnement-adjusted price. This keeps the budget
    line from doing bizarre things.

- **priceUpperBound**: Number

    The upper bound on the tatonnement-adjusted price. This keeps the budget
    line from doing bizarre things.

- **maxAngularDiff**: Number

    

- **marketMaker**: Boolean

    

- **snapPriceToGrid**: Boolean

    

- **priceGrid**: [Number]

    

- **weightVector**: [Number]

    


### Endowment Assignement (Sorting) Options

- **computeEndowment**: Boolean

    

- **Ax**: Number

    

- **Ay**: Number


    
- **Bx**: Number

    

- **By**: Number

    

- **minimizeEquilibriumPrice**: Boolean

    

- **saveAllocation**: Boolean

    

### Visual Options

- **XLimit**: Number

    

- **YLimit**: Number

    

- **labelX**: String

    

- **labelY**: String

    

- **limitAnimDuration**: Number

    

- **plotResult**: Boolean

    

- **showEndowment**: Boolean

    

- **showTable**: Boolean

    

- **showMaxPayouts**: Boolean

    


### Interaction Options

- **constraintsX**: [Number]

    


### Timing Options

- **rounds**: Number

    

- **delay**: Number

    

- **timeLimit**: Number

    

- **pause**: Boolean

    If true, then there is a pause before the start of the period. Otherwise,
    there is no pause.

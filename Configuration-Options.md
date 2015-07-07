### Endowment, Price and Probability Options

- **Ex**: `Number`

    The X value of the subject's starting endowment.

- **Ey**: `Number`

    The Y value of the subject's starting endowment. 

- **Price**: `Number`

    The subject's starting price. The price determines the slope of the budget
    line. The equation of the budget line is:

    `(- price) = (y - Ey) / (x - Ex)`

- **ProbX**: `Number`

    Determines the probability that security X is chosen by the software random
    lotttery. This probability is shown on the axis labels in the interface.

- **useDefaultSelection**: `Boolean`

    If true, then the subject's default selection is their endowment. So if the
    subject presses the confirm button without selecting a point on the budget
    line, the initial endowment is the subject's final choice.

    If false, then the subject has no default selection. Then the confirm button
    cannot be pressed until the subject selects a point on the budget line.

### Tatonnement Options

- **epsilon**: `Number`

    The threshold value for determining when to stop the tatonnement process.

    If the sum of excess demands is less than or equal to `epsilon` for
    `roundsUnderEpsilon` (see below) consecutive rounds, then the tatonnement
    process stops and the period ends.

- **roundsUnderEpsilon**: `Number`

    The number of consecutive rounds that the sum of excess demands needs to be
    at least as low as epsilon in order for the tatonnement process to stop.

- **expectedExcess**: `Number`

    The expected excess demand. Used as a parameter to the tatonnement price
    adjustment algorithm.

- **priceLowerBound**: `Number`

    The lower bound on the tatonnement-adjusted price. This keeps the budget
    line from doing bizarre things.

- **priceUpperBound**: `Number`

    The upper bound on the tatonnement-adjusted price. This keeps the budget
    line from doing bizarre things.

- **maxAngularDiff**: `Number`

    Limits the magnitude of the price change during each tatonnement round.
    If the price change causes the budget line to rotate by more than
    `maxAngularDiff` radians in either direction, then the price change is
    clamped to the proper range.

- **marketMaker**: `Boolean`

    If true, then the market maker parameter of the tatonnement algorithm is set
    to true. I'm not sure what exactly the point of the market maker is.

    When set to true, the points that the subjects select from the budget line
    are not modified. If set to false, then the subjects' final selections are
    modified based on their position relative to their endowment.

- **snapPriceToGrid**: `Boolean`

    If true, then the tatonnement-modified price is snapped to a price grid
    specified by the `priceGrid` options. Otherwise, the modified price is left
    as is.

- **priceGrid**: `[Number]`

    The price grid specifies a set of values that the tatonnement modified price
    should snap or stick to.

    For example, if the result price of the tatonnement algorithm is 0.57, and
    the price grid is `[0.2, 0.27, 0.34, 0.41, 0.48, 0.55, 0.62, 0.69]`, then
    the price will be changed to 0.55, which is the closest grid point to 0.57.

- **weightVector**: `[Number]`

    The list of weights used by the tatonnement algorithm. These numbers
    determine the magnitude of the price change.

    One weight vector entry is used at any given time, starting with the first
    entry. Every time there is a sign change in excess demand between
    consecutive rounds, the next weight vector entry is used.

### Endowment Assignement (Sorting) Options

- **saveAllocation**: `Boolean`

    If true, then the subject's final selection/allocation is stored for
    use in a later period where the endowment is assigned from previous
    selections (see `computeEndowment`).

    If false, the subject's final selection is not stored.

- **computeEndowment**: `Boolean`

    If true, then the `Ex` and `Ey` config entries are ignored and the subject's
    endowment is computed based on the previous selections (saved by
    `saveAllocation`) of *every* subject participating in the experiment.

    In a nutshell the endowment assignment algorithm works by sorting all the
    subjects by some metric, then dividing them into 2 groups and assigning one endowment to each group.

    If false, then `Ex` and `Ey` are the subject's initial endowment.

- **Ax**: `Number`

    The X value of the endowment to be assigned to the first half of the sorted
    subjects.

- **Ay**: `Number`

    The Y value of the endowment to be assigned to the first half of the sorted
    subjects.
    
- **Bx**: `Number`

    The X value of the endowment to be assigned to the second half of the sorted
    subjects.

- **By**: `Number`

    The Y value of the endowment to be assigned to the second half of the sorted
    subjects.

- **minimizeEquilibriumPrice**: `Boolean`

    If true, then the variant of the algorithm that minimizes the 
    equilibrium price is used. If false, then the variant that mazimizes
    equilibrium price is used.

### Visual Options

- **XLimit**: `Number`

    The initial upper bound for the x-axis of the budget line plot. If no limit
    is provided, then the budget line x-intercept is used instead.

- **YLimit**: `Number`

    The initial upper bound for the y-axis of the budget line plot. If no limit
    is provided, then the budget line y-intercept is used instead.

- **labelX**: `String`

    The label/name of the x-axis security. This is used to label the plot and
    other data tables.

- **labelY**: `String`

    The label/name of the y-axis security. This is used to label the plot and
    other data tables.

- **limitAnimDuration**: `Number`

    The duration of the plot boundary animation. At the start of each round, the
    plot limits are animated from their previous values. For the first round of
    each period, both plot limits are animated from 0.

- **plotResult**: `Boolean`

    If true, then the software selected lottery outcome (x or y) is displayed on the subject's plot. Otherwise the outcome is hidden. The outcome is recorded in
    the data file regardless of whether `plotResult` is set.

- **showEndowment**: `Boolean`

    If true, the endowment point is displayed on the budget line plot. If false,
    the endowment is not displayed.

- **showTable**: `Boolean`

    If true, then an information table is displayed to the right of
    the plot. The table shows the subject's current selection and the
    probabilities of both axes/securities. If false, the table is not displayed.

- **showMaxPayouts**: `Boolean`

    If true, then the maximum possible payouts for the round are displayed to
    the right of the plot. If false, the payout information is not displayed.

    The maximum payout text looks like:

    > If **X** you could earn up to **27.5** tokens.
    > If **Y** you could earn up to **49.0** tokens.

### Interaction Options

- **constraintsX**: `[Number]`

    A list of x-values that constrains which points along the budget line are
    selectable. For example, if `constraintsX` is `[0, 27, 47, 78]`, the subject
    is only able to select one of the 4 points on the budget line that have
    x-values of 0, 27, 47, or 78.

    If no constraints are provided, then the subject can choose any point along
    the budget line continuum.

    Undefined behavior may occur if the initial endowment is *outside* the set
    of constraints and `useDefaultSelection` is true.

### Timing Options

- **rounds**: `Number`

    The number of rounds for the given period. If set to 1, then the period is a
    "normal" individual choice period with just 1 selection. If greater than 0,
    then the period is a tatonnement period, and `rounds` is the maximum number
    of rounds.

- **delay**: `Number`

    The amount of time, in seconds, after the period ends that the experiment
    should wait before starting the next period.

- **timeLimit**: `Number`

    The amount of time, in seconds, that the subject has to make their decision
    before the period ends. If set to 0, then there is no time limit.

- **pause**: `Boolean`

    If true, then there is a pause before the start of the period. Otherwise,
    there is no pause.

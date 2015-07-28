## Background: Ebbinghaus Forgetting Curve
![The Forgetting Curve](https://upload.wikimedia.org/wikipedia/commons/4/4e/ForgettingCurve.svg)

Ebbinghaus' forgetting curve hypothesizes the decline of memory retention in time. Simply put, the curve illustrates how information is lost over time when there is no attempt to retain it by reviewing it. A typical graph of the forgetting curve purports to show that humans tend to halve their memory of newly learned knowledge in a matter of days or weeks unless they consciously review the learned material.

This hypothesis is related to the concept of strength of memory, which refers to the durability that memory traces in the brain. The following formula roughly describes their relationship with memory retention:

    R = e^(-t/s)
    with R being memory retention,
    _t_ being time, and
    _s_ being the relative strength of memory.

While memory retention also depends on the difficulty of the learned material and physiological factors such as stress and sleep, Ebbinghaus asserted that the strength of memory could be increased by better memory representations (e.g. with mnemonic techniques) and repetitions based on active recall (it should be spaced repetition). Thus, spending time each day to remember information, such as that for exams, will greatly decrease the effects of the forgetting curve. In fact, reviewing material in the first 24 hours after learning information is the optimum time to re-read notes and reduce the amount of knowledge forgotten.

### Its application in the app
Based on the presented material, the app Effdy will aid the user to review the information in the most effective and optimal time intervals to ensure the memory retention specified by the user. This time interval will be calculated using the formula shown, and will update itself depending on the performance of the user. Each flashcard has an assigned review date, while each topic has a specified retention percentage. The student may change R to any percentage she wants, but it defaults and is recommended to be at least 80%.

## Review calendar
The application provides the student with a "Review calendar" page. In this page the student can see what topics have cards with review date set to today or past their due date, how many cards she has to study for each topic, and an approximate of how much time it will take in minutes. Only topics set for reviewing will appear in the review calendar.

### Approximated time of study

The approximated time of study is calculated through the mean of the total amount of time it takes the student to review one card. The total amount of study time for that card is stored in the **time_answering** field of its card_statistic record. Then, the mean is the result of dividing that amount of time by the total amount of times the card has been answered. Finally, it is divided by 60 to convert it to minutes, as it is stored in seconds:

    d = times_correct + times_incorrect
    if d > 0
        (time_answering / d) / 60
    else
        time_answering / 60

The **time_answering** field is actualized as follows:

1. When the student starts the review of one card, the application keeps record of the starting time.
2. After the student flips the card to see the answer, the app calculates the difference between the starting time and the actual time after the flip.
3. That difference is added to the **time_answering** field.

### Reviewing a flashcard
The number of flashcards that will be reviewed is calculated by counting all the cards with a review date less than or equal to today. In the same way, when a student starts reviewing a topic, all the cards that match this condition are pulled one by one and presented to her. When there are no more cards that fulfill the requisite, then the reviewing stops and the app goes to the topic's show page.

While reviewing, the first thing that appears is the front side of the flashcard. The student can take as long as she wants answering the question. There is a helper textarea available in case the answer is too complicated to keep it all in memory. After she feels she recalls the answer correctly or realizes she doesn't know it, she can flip it by clicking the "Flip" button. The back side of the flashcard shows the correct answer. After comparing her answer with the correct answer, she can decide whether she answered it correctly or incorrectly. The meaning of these options is as follows:

* When a flashcard is answered correctly it means that it was remembered with at least 80% of precision. Therefore, the flashcard is moved one level up, so that the next review date is further way.
* When a flashcard is answered incorrectly, it means that most of its content or very important parts of it were forgotten. Therefore, the flashcard is moved on level down, so that the next review date is closer.
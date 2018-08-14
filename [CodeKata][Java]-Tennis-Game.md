# #Production Code

```java
import java.util.HashMap;
import java.util.Map;

public class TennisGame {

    private final String player1Name;
    private final String player2Name;
    private int player1ScoredTimes;
    private int player2ScoredTimes;

    public TennisGame(String firstPlayer, String secondPlayer) {
        this.player1Name = firstPlayer;
        this.player2Name = secondPlayer;
    }

    public String getScore() {
        if (isScoreDifference())
            return isReadyToWin() ? AdvantageState() : getNormalScore();

        return isDeuce() ? getDeuceScore() : getSameScore();
    }

    private String getSameScore() {
        return getScoreName(player1ScoredTimes) + " All";
    }

    private boolean isDeuce() {
        return player1ScoredTimes >= 3;
    }

    private String getNormalScore() {
        return getScoreName(player1ScoredTimes) + " " + getScoreName(player2ScoredTimes);
    }

    private String AdvantageState() {
        return getAdvantagePlayer() + (hasWinner() ? " Win" : " Advantage");
    }

    private boolean isScoreDifference() {
        return player1ScoredTimes != player2ScoredTimes;
    }

    private String getDeuceScore() {
        return "Deuce";
    }

    private boolean hasWinner() {
        return Math.abs(player1ScoredTimes - player2ScoredTimes) >= 2;
    }

    private boolean isReadyToWin() {
        return player1ScoredTimes > 3 || player2ScoredTimes > 3;
    }

    private String getAdvantagePlayer() {
        return player1ScoredTimes > player2ScoredTimes ? player1Name : player2Name;
    }

    private String getScoreName(int score) {
        Map<Integer, String> scoreTable = new HashMap<>();
        scoreTable.put(0, "Love");
        scoreTable.put(1, "Fifteen");
        scoreTable.put(2, "Thirty");
        scoreTable.put(3, "Forty");
        return scoreTable.get(score);
    }

    public void player1Scored() {
        player1ScoredTimes += 1;
    }

    public void player2Scored() {
        player2ScoredTimes += 1;
    }

    public String getPlayer1Name() {
        return player1Name;
    }

    public String getPlayer2Name() {
        return player2Name;
    }
}

```

## Test Case

```java
import org.junit.Before;
import org.junit.Test;

import static com.google.common.truth.Truth.assertThat;

public class TennisGameTest {

    private TennisGame tennisGame;

    @Before
    public void setUp() throws Exception {
        tennisGame = new TennisGame("Pajace", "Tom");
    }

    @Test
    public void newGameScoreShouldBeLoveAll() {
        String expected = "Love All";
        assertScoreShouldBe(expected);
    }

    @Test
    public void testFifteenLove() {
        String expected = "Fifteen Love";

        player1ScoreTimes(1);
        assertScoreShouldBe(expected);
    }

    private void assertScoreShouldBe(String expected) {
        String actual = tennisGame.getScore();
        assertThat(actual).isEqualTo(expected);
    }

    @Test
    public void testThirtyLove() {
        String expected = "Thirty Love";

        player1ScoreTimes(2);
        assertScoreShouldBe(expected);
    }

    @Test
    public void testFortyLove() {
        String expected = "Forty Love";

        player1ScoreTimes(3);
        assertScoreShouldBe(expected);
    }

    @Test
    public void testLoveFifteen() {
        player2ScoreTimes(1);
        assertScoreShouldBe("Love Fifteen");
    }

    @Test
    public void testLoveThirty() {
        player2ScoreTimes(2);
        assertScoreShouldBe("Love Thirty");
    }

    @Test
    public void testLoveForty() {
        player2ScoreTimes(3);
        assertScoreShouldBe("Love Forty");
    }

    @Test
    public void testFifteenAll() {
        givenTennisGameScore(1, 1);
        assertScoreShouldBe("Fifteen All");
    }

    @Test
    public void testThirtyAll() {
        givenTennisGameScore(2, 2);
        assertScoreShouldBe("Thirty All");
    }

    @Test
    public void TestDeuce() {
        givenTennisGameScore(3, 3);
        assertScoreShouldBe("Deuce");
    }

    @Test
    public void testDeuceWhen4_4() {
        givenTennisGameScore(4, 4);
        assertScoreShouldBe("Deuce");
    }

    @Test
    public void testFirstPlayerAdvantage() {
        givenTennisGameScore(4, 3);
        assertScoreShouldBe(tennisGame.getPlayer1Name() + " Advantage");
    }

    @Test
    public void testSecondPlayerAdvantage() {
        givenTennisGameScore(3, 4);
        assertScoreShouldBe(tennisGame.getPlayer2Name() + " Advantage");
    }

    @Test
    public void testFirstPlayerWin() {
        givenTennisGameScore(5, 3);
        assertScoreShouldBe(tennisGame.getPlayer1Name() + " Win");
    }

    @Test
    public void testSecondPlayerWin() {
        givenTennisGameScore(3, 5);
        assertScoreShouldBe(tennisGame.getPlayer2Name() + " Win");
    }

    @Test
    public void player1Win() {
        givenTennisGameScore(4, 0);
        assertScoreShouldBe(tennisGame.getPlayer1Name() + " Win");
    }

    private void givenTennisGameScore(int player1Score, int player2Score) {
        player1ScoreTimes(player1Score);
        player2ScoreTimes(player2Score);
    }

    private void player2ScoreTimes(int times) {
        for (int i = 0; i < times; i++) {
            tennisGame.player2Scored();
        }
    }

    private void player1ScoreTimes(int times) {
        for (int i = 0; i < times; i++) {
            tennisGame.player1Scored();
        }
    }

}

```
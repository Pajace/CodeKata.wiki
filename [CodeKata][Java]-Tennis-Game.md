# #Production Code

```java
public class TennisGame {

    private final String player1Name;
    private final String player2Name;
    private int player1Score;
    private int player2Score;

    public TennisGame(String player1Name, String player2Name) {
        this.player1Name = player1Name;
        this.player2Name = player2Name;
    }


    public String getScore() {

        if (hasAdvantage() || hasWinner())
            return getHigherScorePlayerName() + (hasWinner() ? " Win" : " Advantage");

        if (isSameScore()) {
            return isReadyToWin() ? "Deuce" : getScoreName(player1Score) + " All";
        }

        return getScoreName(player1Score) + " " + getScoreName(player2Score);
    }

    private boolean isSameScore() {
        return player1Score == player2Score;
    }

    private boolean isReadyToWin() {
        return player1Score >= 3 && player2Score >= 3;
    }

    private String getHigherScorePlayerName() {
        return player1Score > player2Score ? player1Name : player2Name;
    }

    private boolean hasAdvantage() {
        return player1Score >= 3 && player2Score >= 3 && Math.abs(player1Score - player2Score) == 1;
    }

    private boolean hasWinner() {
        return (player1Score >= 4 || player2Score >= 4) && Math.abs(player1Score - player2Score) >= 2;
    }

    private String getScoreName(int score) {
        switch (score) {
            case 0:
                return "Love";
            case 1:
                return "Fifteen";
            case 2:
                return "Thirty";
            case 3:
                return "Forty";
            default:
                throw new IllegalArgumentException(String.valueOf(score));
        }
    }

    public void player1WinTheBall() {
        player1Score += 1;
    }

    public void player2WinTheBall() {
        player2Score += 1;
    }
}

```

## Test Case

```java
import org.junit.Before;
import org.junit.Test;

import static com.google.common.truth.Truth.assertThat;

public class TennisGameTest {

    final private String player1Name = "Pajace";
    final private String player2Name = "Podrida";
    private TennisGame tennisGame;

    private void scoreShouldBe(String expected) {
        String actualScore = tennisGame.getScore();
        assertThat(actualScore).isEqualTo(expected);
    }

    @Before
    public void setUp() throws Exception {
        tennisGame = new TennisGame(player1Name, player2Name);
    }

    @Test
    public void testLoveAll() {
        String expected = "Love All";
        scoreShouldBe(expected);
    }

    @Test
    public void testFifteenLove() {
        String expectedScore = "Fifteen Love";
        player1WinScore(1);
        scoreShouldBe(expectedScore);
    }


    @Test
    public void testThirtyLove() {
        player1WinScore(2);
        scoreShouldBe("Thirty Love");
    }

    @Test
    public void testFortyLove() {
        player1WinScore(3);
        scoreShouldBe("Forty Love");
    }

    @Test
    public void testLoveFifteen() {
        player2WinScore(1);
        scoreShouldBe("Love Fifteen");
    }

    @Test
    public void testLoveThirty() {
        player2WinScore(2);
        scoreShouldBe("Love Thirty");
    }

    @Test
    public void testLoveForty() {
        player2WinScore(3);
        scoreShouldBe("Love Forty");
    }

    @Test
    public void testFifteenAll() {
        createScore(1, 1);
        scoreShouldBe("Fifteen All");
    }

    @Test
    public void testThirtyAll() {
        createScore(2, 2);
        scoreShouldBe("Thirty All");
    }

    @Test
    public void test33Deuce() {
        createScore(3, 3);
        scoreShouldBe("Deuce");
    }

    @Test
    public void test44Deuce() {
        createScore(4, 4);
        scoreShouldBe("Deuce");
    }

    @Test
    public void testFirstPlayer_PajaceWin() {
        createScore(5, 3);
        scoreShouldBe(player1Name + " Win");
    }

    @Test
    public void testSecondPlayerWin() {
        createScore(3, 5);
        scoreShouldBe(player2Name + " Win");
    }

    @Test
    public void testPlayer1Advantage() {
        createScore(4, 3);
        scoreShouldBe(player1Name + " Advantage");
    }

    @Test
    public void testPlayer2Advantage() {
        createScore(3, 4);
        scoreShouldBe(player2Name + " Advantage");
    }

    @Test
    public void testPlayer1Advantage2() {
        createScore(8, 7);
        scoreShouldBe(player1Name + " Advantage");
    }

    @Test
    public void testPlyer1Win() {
        createScore(4, 0);
        scoreShouldBe(player1Name + " Win");
    }

    private void createScore(int player1Score, int player2Score) {
        player1WinScore(player1Score);
        player2WinScore(player2Score);
    }


    private void player2WinScore(int score) {
        for (int i = 0; i < score; i++) {
            tennisGame.player2WinTheBall();
        }
    }

    private void player1WinScore(double score) {
        for (int i = 0; i < score; i++) {
            tennisGame.player1WinTheBall();
        }
    }
}
```
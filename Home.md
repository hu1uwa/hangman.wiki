Welcome to the hangman wiki!
package com.ztb;

/**
 * Created by z on 2017/8/3.
 */
public class HangmanGame {
    private String answer ="";
    private String usedwords = "AEIOU";
    private String result="";
    private char[] resultArray;

    public HangmanGame(){}

    public HangmanGame(String answer) {
        this.answer = answer;
    }


    public String getAnswer() {
        return answer;
    }

    public int getLength() {
        return answer.length();
    }

    public String getUsedWords() {
        return usedwords;
    }

    public String getResult() {
        resultArray = new char[answer.length()];
        for (int i = 0; i < answer.length(); i++) {
            if (include(answer.charAt(i))) {
                resultArray[i]=answer.charAt(i);
            }else{
                resultArray[i]='_';
            }
        }
        return String.valueOf(resultArray);
    }

    private boolean include(char c) {
        for (int i = 0; i < usedwords.length(); i++) {
            if (usedwords.charAt(i) == c) {
                return true;
            }
        }
        return false;
    }

    public String guess(char guessChar) {
        usedwords +=guessChar;
        return getResult();
    }
}
--------------------------------------------
package com.ztb;

import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.*;

/**
 * Created by z on 2017/8/3.
 */
public class HangmanGameTest {
    HangmanGame hangmanGame;

    @Before
    public void setUp() throws Exception {

        hangmanGame = new HangmanGame("TEST");
    }

    @Test
    public void should_return_answer() throws Exception {
        assertEquals("TEST", hangmanGame.getAnswer());
    }

    @Test
    public void should_return_length_of_the_answer() throws Exception {
        assertEquals(4,hangmanGame.getLength());
    }

    @Test
    public void should_return_used_words() throws Exception {
        assertEquals("AEIOU",hangmanGame.getUsedWords());

    }

    @Test
    public void should_return__E__when_the_game_begin() throws Exception {
        assertEquals("_E__",hangmanGame.getResult());
    }

    @Test
    public void test_guess_one_word() throws Exception {
        assertEquals("TE_T",hangmanGame.guess('T'));

    }
}
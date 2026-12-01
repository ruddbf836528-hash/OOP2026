# OOP2026

## Homework1

```java
public class Helloworld {

    public static void main(String[] args) {

        int i, j;

        for(i=0; i<10; i++) {

            for(j=0; j<=i; j++) {
                System.out.print("#");
            }

            System.out.println();
        }

        System.out.println();


        for(i=0; i<10; i++) {

            for(j=i; j<10; j++) {
                System.out.print("#");
            }

            System.out.println();
        }

        System.out.println();
        

        for(i=0; i<10; i++) {

            for(j=0; j<9-i; j++) {
                System.out.print(" ");
            }

            for(; j<10; j++) {
                System.out.print("#");
            }

            System.out.println();
        }

        System.out.println();


        for(i=0; i<10; i++) {

            for(j=0; j<i; j++) {
                System.out.print(" ");
            }

            for(; j<10; j++) {
                System.out.print("#");
            }

            System.out.println();
        }
    }
}
```

![Alt homework11](./images/homework%20images1.png)


## Homework2

```java
public class Helloworld {

    public static void main(String[] args) {

        int a = 1;
        int b = 1;
        int c;

        System.out.print(a + " ");
        System.out.print(b + " ");

        for(int i=3; i<=20; i++) {

            c = a + b;

            System.out.print(c + " ");

            a = b;
            b = c;
        }
    }
}
```

![Alt homework11](./images/homework%20images2.png)


## Homework3

```java
public class Helloworld {

    public static void main(String[] args) {

        int a = 1;
        int b = 1;
        int c;

        for(int i=1; i<=20; i++) {

            c = a + b;

            System.out.println(c + "/" + b + "=" + (double)c / b);

            a = b;
            b = c;
        }
    }
}
```

![Alt homework11](./images/homework%20images3.png)


## Homework4

```java
public class Helloworld {

    public static void main(String[] args) {

        int i, j;

        for(j=1; j<=9; j++) {

            for(i=1; i<=9; i++) {

                System.out.print(i + "*" + j + "=" + i*j + "\t");
            }

            System.out.println();
        }
    }
}
```

![Alt homework11](./images/homework%20images4.png)


## Homework5 Gregory–Leibniz series

```java
public class Helloworld {

    public static void main(String[] args) {

        int i, n=100, sign=1;
        double sum=0;

        for(i=0; i<n; i++) {
            sum += sign*4./(2.*i+1.);
            sign *= -1;
        }

        System.out.println(sum);
    }
}
```

![Alt homework11](./images/homework%20images5-1.png)


## Homework5 Madhava series

```java
public class Helloworld {

    public static void main(String[] args) {

        int i, n=100, sign=1;
        double sum=0;

        for(i=0; i<n; i++) {
            sum += sign*1./((2.*i+1.)*Math.pow(3., i));
            sign *= -1;
        }

        System.out.println(Math.sqrt(12)*sum);
    }
}
```

![Alt homework11](./images/homework%20images5-2.png)


## Homework6

```java
public class Helloworld {

    public static void main(String[] args) {

        int i, j, n=10;

        int binomial[][] = new int[n][n];

        for(i=0; i<n; i++) {
            binomial[i][0] = binomial[i][i] = 1;
        }

        for(i=2; i<n; i++) {
            for(j=1; j<i; j++) {
                binomial[i][j]
                        = binomial[i-1][j-1]
                        + binomial[i-1][j];
            }
        }

        printArray(n, binomial);
    }

    static void printArray(int n, int binomial[][]) {

        int i, j;

        for(i=0; i<n; i++) {

            for(j=0; j<=i; j++) {
                System.out.print(binomial[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

![Alt homework11](./images/homework%20images6.png)


## Homework7

```java
public class Helloworld {

    public static void main(String[] args) {

        int data[] = new int[20];

        for(int i=0; i<20; i++) {
            data[i] = (int)(Math.random()*100);
        }


        for(int i=0; i<19; i++) {

            int min = i;

            for(int j=i+1; j<20; j++) {

                if(data[j] < data[min]) {
                    min = j;
                }
            }

            int temp = data[i];
            data[i] = data[min];
            data[min] = temp;
        }


        for(int i=0; i<20; i++) {
            System.out.println(data[i]);
        }
    }
}
```

![Alt homework11](./images/homework%20images7.png)


## Homework8

```java
public class Helloworld {

    public static void main(String[] args) {

        int score[][] = new int[30][5];

        for(int i=0; i<30; i++) {

            score[i][4] = 0;

            for(int j=0; j<4; j++) {

                score[i][j] = (int)(Math.random()*101);

                score[i][4] = score[i][4] + score[i][j];
            }
        }


        for(int i=0; i<30; i++) {

            System.out.print((i+1) + " ");

            for(int j=0; j<5; j++) {

                System.out.print(score[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

![Alt homework11](./images/homework%20images8.png)


## Homework10

```java
public class Histogram {

    public static void main(String[] args) {

        int array_count, max_value, bin_size, display_scale, hist_size;

        if(args.length != 4)
            return;

        array_count = Integer.parseInt(args[0]);
        max_value = Integer.parseInt(args[1]);
        bin_size = Integer.parseInt(args[2]);
        display_scale = Integer.parseInt(args[3]);

        hist_size = max_value / bin_size;


        int[] arr = new int[array_count];
        int[] hist = new int[hist_size];


        for(int i=0; i<array_count; i++) {
            arr[i] = (int)(Math.random() * max_value);
        }
        
        
        for(int i=0; i<array_count; i++) {
            System.out.print(arr[i] + " ");
        }

        System.out.println();


        for(int i=0; i<array_count; i++) {
            hist[arr[i] / bin_size]++;
        }


        for(int i=0; i<hist_size; i++) {
            System.out.print(hist[i] + " ");
        }

        System.out.println();

        
        for(int i=0; i<hist_size; i++) {

            System.out.printf("%d~%d\t",
                    i * bin_size,
                    (i + 1) * bin_size - 1);

            for(int j=0; j<hist[i] / display_scale; j++) {
                System.out.print("#");
            }

            System.out.println();
        }
    }
}
```

![Alt homework11](./images/homework%20images10.png)


## Homework11

```java
public class Helloworld {

    public static void main(String[] args) {

        int array_count;

        if(args.length != 1)
            return;

        array_count = Integer.parseInt(args[0]);

        int[] arr = new int[array_count];

        for(int i=0; i<array_count; i++) {
            arr[i] = (int)(Math.random()*100);
        }

        for(int i=0; i<array_count; i++) {
            System.out.print(arr[i] + " ");
        }

        System.out.println();

        double sum = 0;

        for(int i=0; i<array_count; i++) {
            sum += arr[i];
        }

        System.out.printf("arithmetic mean : = %f\n",
                sum/array_count);

        double prod = 1;

        for(int i=0; i<array_count; i++) {
            prod *= arr[i];
        }

        System.out.printf("geometric mean : = %f\n",
                Math.pow(prod, (double)1.0/array_count));

        double inverse_sum = 0;

        for(int i=0; i<array_count; i++) {
            inverse_sum += 1.0/arr[i];
        }

        System.out.printf("harmonic mean : = %f\n",
                array_count/inverse_sum);

        for(int i=0; i<array_count-1; i++) {

            int min = i;

            for(int j=i+1; j<array_count; j++) {

                if(arr[j] < arr[min]) {
                    min = j;
                }
            }

            int temp = arr[i];
            arr[i] = arr[min];
            arr[min] = temp;
        }

        double median;

        if(array_count % 2 == 0) {
            median = (arr[array_count/2-1]
                    + arr[array_count/2]) / 2.0;
        }
        else {
            median = arr[array_count/2];
        }

        System.out.printf("median : = %f\n", median);
    }
}
```

![Alt homework11](./images/homework%20images11.png)


## Homework13

```java
import java.util.Scanner;

public class Helloworld {

    public static void main(String[] args) {

        int out;

        while(true) {

            Scanner scanner = new Scanner(System.in);

            System.out.print("> ");

            String inputString = scanner.nextLine();

            String[] arrOfStr = inputString.split(" ");

            if(arrOfStr.length == 3) {

                int num1 = Integer.parseInt(arrOfStr[0]);
                int num2 = Integer.parseInt(arrOfStr[2]);

                if(arrOfStr[1].equals("+")) {
                    out = num1 + num2;
                    System.out.println(out);
                }
                else if(arrOfStr[1].equals("-")) {
                    out = num1 - num2;
                    System.out.println(out);
                }
                else if(arrOfStr[1].equals("#")) {
                    out = num1 * num2;
                    System.out.println(out);
                }
                else if(arrOfStr[1].equals("/")) {
                    out = num1 / num2;
                    System.out.println(out);
                }
            }

            else if(arrOfStr.length == 5) {

                int num1 = Integer.parseInt(arrOfStr[0]);
                int num2 = Integer.parseInt(arrOfStr[2]);
                int num3 = Integer.parseInt(arrOfStr[4]);

                String op1 = arrOfStr[1];
                String op2 = arrOfStr[3];

                if((op1.equals("+") || op1.equals("-"))
                        && (op2.equals("#") || op2.equals("/"))) {

                    int temp;

                    if(op2.equals("#"))
                        temp = num2 * num3;
                    else
                        temp = num2 / num3;

                    if(op1.equals("+"))
                        out = num1 + temp;
                    else
                        out = num1 - temp;

                    System.out.println(out);
                }

                else {

                    if(op1.equals("+"))
                        out = num1 + num2;
                    else if(op1.equals("-"))
                        out = num1 - num2;
                    else if(op1.equals("#"))
                        out = num1 * num2;
                    else
                        out = num1 / num2;

                    if(op2.equals("+"))
                        out = out + num3;
                    else if(op2.equals("-"))
                        out = out - num3;
                    else if(op2.equals("#"))
                        out = out * num3;
                    else
                        out = out / num3;

                    System.out.println(out);
                }
            }
        }
    }
}
```

![Alt homework11](./images/homework%20images13.png)


## Homework14

```
class Numbers {

    int num[];

    Numbers(int num[]) {
        this.num = num;
    }

    double getTotal() {
        double sum = 0;

        for(int i=0; i<num.length; i++)
            sum += num[i];

        return sum;
    }

    double getArithmeticMean() {
        return getTotal() / num.length;
    }

    double getHarmonicMean() {
        double sum = 0;

        for(int i=0; i<num.length; i++)
            sum += 1.0 / num[i];

        return num.length / sum;
    }

    double getGeometricMean() {
        double prod = 1;

        for(int i=0; i<num.length; i++)
            prod *= num[i];

        return Math.pow(prod, 1.0 / num.length);
    }

    int getMedian() {
        sorting();

        if(num.length % 2 == 0)
            return (num[num.length/2 - 1] + num[num.length/2]) / 2;
        else
            return num[num.length/2];
    }

    void sorting() {

        for(int i=0; i<num.length-1; i++) {

            int min = i;

            for(int j=i+1; j<num.length; j++) {

                if(num[j] < num[min])
                    min = j;
            }

            int temp = num[i];
            num[i] = num[min];
            num[min] = temp;
        }
    }

    void drawHistogram(int start, int end, int binCount) {

        int binSize = (end - start) / binCount;
        int hist[] = new int[binCount];

        for(int i=0; i<num.length; i++) {

            if(num[i] >= start && num[i] < end) {

                int index = (num[i] - start) / binSize;
                hist[index]++;
            }
        }

        for(int i=0; i<binCount; i++) {

            int binStart = start + i * binSize;
            int binEnd = binStart + binSize - 1;

            System.out.printf("%2d~%2d : ", binStart, binEnd);

            for(int j=0; j<hist[i]; j++)
                System.out.print("#");

            System.out.println();
        }
    }

    void display() {

        System.out.printf("%3d :", num.length);

        for(int i=0; i<num.length; i++)
            System.out.printf("%3d ", num[i]);

        System.out.println();
    }
}


public class Helloworld {

    public static void main(String[] args) {

        int size = 100;

        int data[] = new int[size];

        for(int i=0; i<size; i++)
            data[i] = (int)(Math.random()*100);

        Numbers obj = new Numbers(data);

        obj.display();

        System.out.printf("Arithmetic Mean : %5.2f\n",
                obj.getArithmeticMean());

        System.out.printf("Geometric Mean  : %5.2f\n",
                obj.getGeometricMean());

        System.out.printf("Harmonic Mean   : %5.2f\n",
                obj.getHarmonicMean());

        System.out.printf("Median          : %d\n",
                obj.getMedian());

        obj.drawHistogram(0, 100, 10);
    }
}
```

![Alt homework11](./images/homework%20images14.png)

## Homework15

c2048
```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Random;

/**
 * 2048 game engine. UI-free, so its rules can be tested independently.
 * Compatible with the two-file structure from the classroom exercise.
 */
public class C2048 {
    static final int SIZE = 4;
    private static final int UNDO_LIMIT = 10;

    int value[][] = new int[SIZE][SIZE];
    int score;
    int moves;
    MoveResult lastMove;

    private final Random random = new Random();
    private final ArrayDeque<Snapshot> history = new ArrayDeque<Snapshot>();

    C2048() {
        init();
    }

    void init() {
        for (int[] row : value) {
            Arrays.fill(row, 0);
        }
        score = 0;
        moves = 0;
        lastMove = null;
        history.clear();
        update();
        update();
    }

    // Preserves the teacher's 2/4 random-tile rule (50% / 50%).
    void update() {
        spawnTile();
    }

    private Spawn spawnTile() {
        List<Cell> empty = new ArrayList<Cell>();
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (value[r][c] == 0) empty.add(new Cell(r, c));
            }
        }
        if (empty.isEmpty()) return null;

        Cell cell = empty.get(random.nextInt(empty.size()));
        int number = (random.nextInt(2) + 1) * 2;
        value[cell.row][cell.col] = number;
        return new Spawn(cell.row, cell.col, number);
    }

    void left()  { move(0); }
    void right() { move(1); }
    void up()    { move(2); }
    void down()  { move(3); }

    /** Directions: 0=left, 1=right, 2=up, 3=down. */
    boolean move(int direction) {
        if (direction < 0 || direction > 3) {
            throw new IllegalArgumentException("Unknown direction: " + direction);
        }
        int[][] before = copy(value);
        int[][] next = new int[SIZE][SIZE];
        List<Motion> motions = new ArrayList<Motion>();
        List<Cell> mergedCells = new ArrayList<Cell>();
        int gained = 0;

        for (int line = 0; line < SIZE; line++) {
            List<SourceTile> compact = new ArrayList<SourceTile>();
            for (int p = 0; p < SIZE; p++) {
                Cell source = position(direction, line, p);
                int v = before[source.row][source.col];
                if (v != 0) compact.add(new SourceTile(source.row, source.col, v));
            }

            int destinationIndex = 0;
            for (int p = 0; p < compact.size();) {
                SourceTile first = compact.get(p);
                Cell destination = position(direction, line, destinationIndex++);

                if (p + 1 < compact.size() && first.number == compact.get(p + 1).number) {
                    SourceTile second = compact.get(p + 1);
                    int sum = first.number * 2;
                    next[destination.row][destination.col] = sum;
                    gained += sum;
                    motions.add(new Motion(first.row, first.col, destination.row, destination.col, first.number));
                    motions.add(new Motion(second.row, second.col, destination.row, destination.col, second.number));
                    mergedCells.add(destination);
                    p += 2;
                } else {
                    next[destination.row][destination.col] = first.number;
                    motions.add(new Motion(first.row, first.col, destination.row, destination.col, first.number));
                    p++;
                }
            }
        }

        if (Arrays.deepEquals(before, next)) {
            lastMove = null;
            return false;
        }

        history.addLast(new Snapshot(before, score, moves));
        if (history.size() > UNDO_LIMIT) history.removeFirst();

        for (int r = 0; r < SIZE; r++) {
            System.arraycopy(next[r], 0, value[r], 0, SIZE);
        }
        score += gained;
        moves++;
        Spawn spawn = spawnTile();
        lastMove = new MoveResult(motions, mergedCells, spawn, gained);
        return true;
    }

    boolean undo() {
        if (history.isEmpty()) return false;
        Snapshot old = history.removeLast();
        for (int r = 0; r < SIZE; r++) {
            System.arraycopy(old.board[r], 0, value[r], 0, SIZE);
        }
        score = old.score;
        moves = old.moves;
        lastMove = null;
        return true;
    }

    boolean canUndo() { return !history.isEmpty(); }
    int undoCount() { return history.size(); }

    boolean hasWon() {
        return highestTile() >= 2048;
    }

    int highestTile() {
        int max = 0;
        for (int[] row : value) {
            for (int n : row) max = Math.max(max, n);
        }
        return max;
    }

    boolean canMove() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (value[r][c] == 0) return true;
                if (r + 1 < SIZE && value[r][c] == value[r + 1][c]) return true;
                if (c + 1 < SIZE && value[r][c] == value[r][c + 1]) return true;
            }
        }
        return false;
    }

    // Simple, validated save format for restoring a game after closing Eclipse.
    String exportState() {
        StringBuilder out = new StringBuilder("1,").append(score).append(',').append(moves);
        for (int[] row : value) {
            for (int n : row) out.append(',').append(n);
        }
        return out.toString();
    }

    boolean importState(String encoded) {
        if (encoded == null || encoded.isEmpty()) return false;
        String[] parts = encoded.split(",", -1);
        if (parts.length != 19 || !"1".equals(parts[0])) return false;
        try {
            int newScore = Integer.parseInt(parts[1]);
            int newMoves = Integer.parseInt(parts[2]);
            if (newScore < 0 || newMoves < 0 || newScore > 1000000000 || newMoves > 10000000) return false;
            int[][] candidate = new int[SIZE][SIZE];
            int filled = 0;
            for (int r = 0; r < SIZE; r++) {
                for (int c = 0; c < SIZE; c++) {
                    int n = Integer.parseInt(parts[3 + r * SIZE + c]);
                    if (n != 0 && (n < 2 || (n & (n - 1)) != 0 || n > (1 << 29))) return false;
                    candidate[r][c] = n;
                    if (n != 0) filled++;
                }
            }
            if (filled < 2) return false;
            for (int r = 0; r < SIZE; r++) System.arraycopy(candidate[r], 0, value[r], 0, SIZE);
            score = newScore;
            moves = newMoves;
            lastMove = null;
            history.clear();
            return true;
        } catch (NumberFormatException ex) {
            return false;
        }
    }

    void display() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) System.out.printf("%3d ", value[r][c]);
            System.out.println();
        }
        System.out.println();
    }

    private static Cell position(int direction, int line, int p) {
        if (direction == 0) return new Cell(line, p);
        if (direction == 1) return new Cell(line, SIZE - 1 - p);
        if (direction == 2) return new Cell(p, line);
        return new Cell(SIZE - 1 - p, line);
    }

    private static int[][] copy(int[][] board) {
        int[][] result = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++) System.arraycopy(board[r], 0, result[r], 0, SIZE);
        return result;
    }

    static final class Cell {
        final int row, col;
        Cell(int row, int col) { this.row = row; this.col = col; }
    }

    private static final class SourceTile {
        final int row, col, number;
        SourceTile(int row, int col, int number) {
            this.row = row; this.col = col; this.number = number;
        }
    }

    static final class Motion {
        final int fromRow, fromCol, toRow, toCol, number;
        Motion(int fr, int fc, int tr, int tc, int n) {
            fromRow = fr; fromCol = fc; toRow = tr; toCol = tc; number = n;
        }
    }

    static final class Spawn {
        final int row, col, number;
        Spawn(int row, int col, int number) {
            this.row = row; this.col = col; this.number = number;
        }
    }

    static final class MoveResult {
        final List<Motion> motions;
        final List<Cell> mergedCells;
        final Spawn spawn;
        final int gained;
        MoveResult(List<Motion> motions, List<Cell> mergedCells, Spawn spawn, int gained) {
            this.motions = motions;
            this.mergedCells = mergedCells;
            this.spawn = spawn;
            this.gained = gained;
        }
    }

    private static final class Snapshot {
        final int[][] board;
        final int score, moves;
        Snapshot(int[][] board, int score, int moves) {
            this.board = board; this.score = score; this.moves = moves;
        }
    }
}
```

c2048 plqyer
```java
import java.awt.Color;
import java.awt.Cursor;
import java.awt.Dimension;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.GradientPaint;
import java.awt.Graphics;
import java.awt.Graphics2D;
import java.awt.Point;
import java.awt.RenderingHints;
import java.awt.event.ActionEvent;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.awt.event.MouseMotionAdapter;
import java.awt.geom.RoundRectangle2D;
import java.text.NumberFormat;
import java.util.Locale;
import java.util.prefs.Preferences;

import javax.swing.AbstractAction;
import javax.swing.JComponent;
import javax.swing.JFrame;
import javax.swing.JOptionPane;
import javax.swing.JPanel;
import javax.swing.KeyStroke;
import javax.swing.SwingUtilities;
import javax.swing.Timer;

/**
 * Premium 2048 Swing UI. No external libraries, images or font files required.
 * Run THIS class from Eclipse: C2048Player.java -> Run As -> Java Application.
 */
@SuppressWarnings({"serial", "this-escape"})
public class C2048Player extends JFrame {
    private static final int DESIGN_W = 570;
    private static final int DESIGN_H = 920;
    private static final int BOARD_X = 50, BOARD_Y = 273, BOARD_SIZE = 470;
    private static final int PAD = 14, GAP = 10;
    private static final double CELL = (BOARD_SIZE - 2.0 * PAD - 3.0 * GAP) / 4.0;
    private static final long ANIMATION_NS = 260_000_000L;
    private static final int NONE = 0, HELP = 1, WIN = 2, LOST = 3;

    private static final Color INK = new Color(37, 50, 57);
    private static final Color MUTED = new Color(113, 113, 111);
    private static final Color ACCENT = new Color(35, 93, 93);
    private static final Color BOARD_BG = new Color(182, 169, 155);
    private static final Color EMPTY = new Color(205, 195, 184);
    private static final Color CREAM = new Color(250, 248, 244);
    private static final String FONT = "SansSerif";

    private final C2048 obj = new C2048();
    private final GameCanvas canvas = new GameCanvas();
    private final Timer animationTimer;
    private C2048.MoveResult animation;
    private long animationStarted;
    private int pendingDirection = -1;
    private int overlay = NONE;
    private int bestScore;
    private boolean winAcknowledged;
    private String feedback = "방향키 또는 WASD로 시작하세요";
    private final Preferences preferences;

    public C2048Player() {
        super("2048  |  JAVA EDITION");

        Preferences p = null;
        try {
            p = Preferences.userNodeForPackage(C2048Player.class);
            bestScore = p.getInt("bestScore", 0);
            obj.importState(p.get("gameState", ""));
            bestScore = Math.max(bestScore, obj.score);
        } catch (RuntimeException ex) {
            // The game still works if system preference storage is unavailable.
            bestScore = 0;
        }
        preferences = p;
        winAcknowledged = obj.hasWon();
        if (!obj.canMove()) overlay = LOST;

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setContentPane(canvas);
        canvas.setPreferredSize(new Dimension(DESIGN_W, DESIGN_H));
        pack();
        setMinimumSize(new Dimension(485, 800));
        setLocationRelativeTo(null);

        bind("LEFT",  () -> makeMove(0));
        bind("RIGHT", () -> makeMove(1));
        bind("UP",    () -> makeMove(2));
        bind("DOWN",  () -> makeMove(3));
        bind("A", () -> makeMove(0));
        bind("D", () -> makeMove(1));
        bind("W", () -> makeMove(2));
        bind("S", () -> makeMove(3));
        bind("Z", this::undo);
        bind("BACK_SPACE", this::undo);
        bind("R", this::newGame);
        bind("H", this::showHelp);
        bind("ESCAPE", this::dismissOverlay);

        animationTimer = new Timer(16, event -> tickAnimation());
        animationTimer.setCoalesce(true);
        setVisible(true);
    }

    private void bind(String key, Runnable handler) {
        String name = "2048." + key;
        JComponent root = getRootPane();
        root.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW)
                .put(KeyStroke.getKeyStroke(key), name);
        root.getActionMap().put(name, new AbstractAction() {
            @Override
            public void actionPerformed(ActionEvent e) { handler.run(); }
        });
    }

    private void makeMove(int dir) {
        if (overlay != NONE) return;
        if (animation != null) {
            pendingDirection = dir; // Buffer one move for smooth keyboard play.
            return;
        }
        // Use the same left/right/up/down entry points as the professor's code.
        switch (dir) {
            case 0: obj.left(); break;
            case 1: obj.right(); break;
            case 2: obj.up(); break;
            case 3: obj.down(); break;
            default: throw new IllegalArgumentException("direction");
        }
        if (obj.lastMove == null) {
            feedback = "이 방향으로 움직일 수 없어요";
            canvas.repaint();
            return;
        }

        animation = obj.lastMove;
        animationStarted = System.nanoTime();
        if (obj.score > bestScore) bestScore = obj.score;
        feedback = animation.gained > 0
                ? "+" + number(animation.gained) + "점! 멋진 합치기"
                : "좋아요, 계속 움직여 보세요";
        saveProgress();
        animationTimer.start();
        canvas.repaint();
    }

    private void tickAnimation() {
        if (animation == null) {
            animationTimer.stop();
            return;
        }
        if (System.nanoTime() - animationStarted >= ANIMATION_NS) {
            animationTimer.stop();
            animation = null;
            updateEnding();
            if (overlay == NONE && pendingDirection != -1) {
                int next = pendingDirection;
                pendingDirection = -1;
                makeMove(next);
            }
        }
        canvas.repaint();
    }

    private void updateEnding() {
        if (obj.hasWon() && !winAcknowledged) {
            overlay = WIN;
        } else if (!obj.canMove()) {
            overlay = LOST;
        }
    }

    private void stopAnimation() {
        animationTimer.stop();
        animation = null;
        pendingDirection = -1;
    }

    private void undo() {
        if (overlay == HELP) return;
        stopAnimation();
        if (obj.undo()) {
            overlay = NONE;
            feedback = "한 수 되돌렸어요";
            saveProgress();
        } else {
            feedback = "되돌릴 수 있는 수가 없어요";
        }
        canvas.repaint();
    }

    private void newGame() {
        if (obj.moves > 0) {
            int choice = JOptionPane.showConfirmDialog(this,
                    "현재 게임을 끝내고 새 게임을 시작할까요?",
                    "새 게임", JOptionPane.YES_NO_OPTION, JOptionPane.QUESTION_MESSAGE);
            if (choice != JOptionPane.YES_OPTION) return;
        }
        stopAnimation();
        obj.init();
        overlay = NONE;
        winAcknowledged = false;
        feedback = "새 게임이 시작됐어요. 행운을 빌어요!";
        saveProgress();
        canvas.repaint();
    }

    private void showHelp() {
        if (animation != null) return;
        overlay = HELP;
        canvas.repaint();
    }

    private void dismissOverlay() {
        if (overlay == WIN) winAcknowledged = true;
        if (overlay == HELP || overlay == WIN) overlay = NONE;
        canvas.repaint();
    }

    private void saveProgress() {
        if (preferences == null) return;
        try {
            preferences.put("gameState", obj.exportState());
            preferences.putInt("bestScore", bestScore);
        } catch (RuntimeException ignored) {
            // Game remains playable when preferences cannot be written.
        }
    }

    private static String number(int v) {
        return NumberFormat.getIntegerInstance(Locale.US).format(v);
    }

    private static Color color(int tile) {
        switch (tile) {
            case 2: return new Color(239, 232, 218);
            case 4: return new Color(236, 223, 200);
            case 8: return new Color(237, 170, 115);
            case 16: return new Color(237, 144, 103);
            case 32: return new Color(230, 119, 91);
            case 64: return new Color(215, 92, 77);
            case 128: return new Color(231, 193, 102);
            case 256: return new Color(228, 181, 88);
            case 512: return new Color(224, 161, 74);
            case 1024: return new Color(208, 146, 63);
            case 2048: return new Color(31, 109, 104);
            default: return tile > 2048 ? new Color(29, 82, 84) : EMPTY;
        }
    }

    @SuppressWarnings("serial")
    private final class GameCanvas extends JPanel {
        private final java.awt.geom.Rectangle2D.Double newGameButton = rect(50, 819, 178, 54);
        private final java.awt.geom.Rectangle2D.Double undoButton = rect(238, 819, 121, 54);
        private final java.awt.geom.Rectangle2D.Double helpButton = rect(369, 819, 151, 54);
        private final java.awt.geom.Rectangle2D.Double overlayPrimary = rect(113, 632, 344, 53);
        private final java.awt.geom.Rectangle2D.Double overlaySecondary = rect(113, 692, 344, 43);
        private Point pressPoint;
        private int hover = -1;

        GameCanvas() {
            setOpaque(true);
            setBackground(CREAM);
            setDoubleBuffered(true);
            addMouseListener(new MouseAdapter() {
                @Override public void mousePressed(MouseEvent e) {
                    pressPoint = intoDesign(e.getPoint());
                }
                @Override public void mouseReleased(MouseEvent e) {
                    Point to = intoDesign(e.getPoint());
                    if (pressPoint == null || to == null) return;
                    int dx = to.x - pressPoint.x, dy = to.y - pressPoint.y;
                    if (insideBoard(pressPoint) && Math.max(Math.abs(dx), Math.abs(dy)) >= 35) {
                        makeMove(Math.abs(dx) > Math.abs(dy) ? (dx < 0 ? 0 : 1) : (dy < 0 ? 2 : 3));
                    } else if (Math.abs(dx) < 12 && Math.abs(dy) < 12) {
                        clickAt(to);
                    }
                    pressPoint = null;
                }
            });
            addMouseMotionListener(new MouseMotionAdapter() {
                @Override public void mouseMoved(MouseEvent e) {
                    Point p = intoDesign(e.getPoint());
                    int over = hit(p);
                    if (hover != over) {
                        hover = over;
                        setCursor(Cursor.getPredefinedCursor(over == -1 ? Cursor.DEFAULT_CURSOR : Cursor.HAND_CURSOR));
                        repaint();
                    }
                }
            });
        }

        private java.awt.geom.Rectangle2D.Double rect(double x, double y, double w, double h) {
            return new java.awt.geom.Rectangle2D.Double(x, y, w, h);
        }

        private Point intoDesign(Point point) {
            double scale = Math.min(getWidth() / (double) DESIGN_W, getHeight() / (double) DESIGN_H);
            if (scale <= 0) return null;
            double xOffset = (getWidth() - DESIGN_W * scale) / 2;
            double yOffset = (getHeight() - DESIGN_H * scale) / 2;
            return new Point((int) ((point.x - xOffset) / scale), (int) ((point.y - yOffset) / scale));
        }

        private boolean insideBoard(Point p) {
            return p != null && p.x >= BOARD_X && p.x <= BOARD_X + BOARD_SIZE
                    && p.y >= BOARD_Y && p.y <= BOARD_Y + BOARD_SIZE;
        }

        private int hit(Point p) {
            if (p == null) return -1;
            if (overlay != NONE) {
                if (overlayPrimary.contains(p)) return 3;
                if ((overlay == WIN || overlay == LOST) && overlaySecondary.contains(p)) return 4;
                return -1;
            }
            if (newGameButton.contains(p)) return 0;
            if (undoButton.contains(p) && obj.canUndo()) return 1;
            if (helpButton.contains(p)) return 2;
            return -1;
        }

        private void clickAt(Point p) {
            int action = hit(p);
            switch (action) {
                case 0: newGame(); break;
                case 1: undo(); break;
                case 2: showHelp(); break;
                case 3:
                    if (overlay == HELP || overlay == WIN) dismissOverlay();
                    else if (overlay == LOST) undo();
                    break;
                case 4:
                    if (overlay == WIN || overlay == LOST) {
                        // Avoid showing a redundant confirmation while a game is already finished.
                        stopAnimation();
                        obj.init();
                        overlay = NONE;
                        winAcknowledged = false;
                        feedback = "새 게임이 시작됐어요. 행운을 빌어요!";
                        saveProgress();
                        repaint();
                    }
                    break;
                default: break;
            }
        }

        @Override
        protected void paintComponent(Graphics g) {
            super.paintComponent(g);
            Graphics2D d = (Graphics2D) g.create();
            d.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
            d.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);
            d.setRenderingHint(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);
            double scale = Math.min(getWidth() / (double) DESIGN_W, getHeight() / (double) DESIGN_H);
            d.translate((getWidth() - DESIGN_W * scale) / 2, (getHeight() - DESIGN_H * scale) / 2);
            d.scale(scale, scale);
            drawBackground(d);
            drawHeader(d);
            drawProgress(d);
            drawBoard(d);
            drawFooter(d);
            if (overlay != NONE) drawOverlay(d);
            d.dispose();
        }

        private void drawBackground(Graphics2D g) {
            g.setPaint(new GradientPaint(0, 0, new Color(251, 250, 247), 570, 920, new Color(244, 239, 230)));
            g.fillRect(0, 0, DESIGN_W, DESIGN_H);
            g.setColor(new Color(223, 212, 195, 48));
            g.fillOval(405, -105, 305, 305);
            g.fillOval(-160, 705, 285, 285);
            g.setColor(new Color(203, 189, 169, 70));
            g.fillRoundRect(50, 893, 470, 1, 1, 1);
        }

        private void drawHeader(Graphics2D g) {
            round(g, 50, 42, 149, 34, 17, INK);
            label(g, "NOVA  /  2048", 124, 64, 13, Font.BOLD, Color.WHITE, true);
            label(g, "JAVA SWING · HW15", 518, 64, 11, Font.BOLD, MUTED, false, true);

            label(g, "2048", 45, 169, 79, Font.BOLD, INK, false);
            label(g, "같은 숫자를 합쳐 목표를 달성하세요", 51, 201, 15, Font.PLAIN, MUTED, false);

            scoreCard(g, 314, 104, 98, 84, "SCORE", obj.score, false);
            scoreCard(g, 422, 104, 98, 84, "BEST", bestScore, true);

            if (animation != null && animation.gained > 0) {
                double t = Math.min(1, (System.nanoTime() - animationStarted) / (double) ANIMATION_NS);
                Graphics2D flash = (Graphics2D) g.create();
                flash.setComposite(java.awt.AlphaComposite.getInstance(java.awt.AlphaComposite.SRC_OVER,
                        (float) Math.max(0, 1 - t)));
                label(flash, "+" + number(animation.gained), 364, 91 - 15 * t, 17, Font.BOLD,
                        ACCENT, true);
                flash.dispose();
            }
        }

        private void scoreCard(Graphics2D g, int x, int y, int w, int h, String title, int points, boolean best) {
            round(g, x, y + 3, w, h, 16, new Color(34, 47, 54, 17));
            round(g, x, y, w, h, 16, best ? new Color(235, 227, 213) : new Color(225, 235, 229));
            label(g, title, x + w / 2.0, y + 27, 11, Font.BOLD,
                    best ? new Color(119, 106, 90) : new Color(63, 111, 100), true);
            String value = number(points);
            int size = value.length() > 6 ? 19 : value.length() > 4 ? 22 : 26;
            label(g, value, x + w / 2.0, y + 60, size, Font.BOLD, INK, true);
        }

        private void drawProgress(Graphics2D g) {
            int max = Math.max(2, obj.highestTile());
            int currentLevel = 31 - Integer.numberOfLeadingZeros(max);
            double percent = Math.min(1, Math.max(0, (currentLevel - 1) / 10.0));
            int next = max >= 2048 ? max : max * 2;
            label(g, "최고 타일  " + number(max), 50, 242, 13, Font.BOLD, INK, false);
            label(g, max >= 2048 ? "목표 달성!" : "다음 목표  " + number(next),
                    520, 242, 13, Font.BOLD, ACCENT, false, true);
            round(g, 50, 253, 470, 6, 3, new Color(222, 213, 201));
            if (percent > 0) round(g, 50, 253, Math.max(6, 470 * percent), 6, 3, ACCENT);
        }

        private void drawBoard(Graphics2D g) {
            round(g, BOARD_X, BOARD_Y + 7, BOARD_SIZE, BOARD_SIZE, 26, new Color(59, 45, 31, 27));
            round(g, BOARD_X, BOARD_Y, BOARD_SIZE, BOARD_SIZE, 26, BOARD_BG);

            for (int row = 0; row < 4; row++) {
                for (int col = 0; col < 4; col++) {
                    double x = cellX(col), y = cellY(row);
                    round(g, x, y, CELL, CELL, 16, EMPTY);
                }
            }

            double time = animation == null ? 1.0
                    : Math.min(1.0, (System.nanoTime() - animationStarted) / (double) ANIMATION_NS);
            final double slideEnd = 0.55;
            if (animation != null && time < slideEnd) {
                double t = 1 - Math.pow(1 - time / slideEnd, 3); // ease-out
                for (C2048.Motion m : animation.motions) {
                    double x = lerp(cellX(m.fromCol), cellX(m.toCol), t);
                    double y = lerp(cellY(m.fromRow), cellY(m.toRow), t);
                    drawTile(g, x, y, m.number, 1.0, 1f);
                }
            } else {
                double after = animation == null ? 1.0 : (time - slideEnd) / (1 - slideEnd);
                for (int row = 0; row < 4; row++) {
                    for (int col = 0; col < 4; col++) {
                        int n = obj.value[row][col];
                        if (n == 0) continue;
                        double scale = 1;
                        if (animation != null) {
                            if (animation.spawn != null && animation.spawn.row == row && animation.spawn.col == col) {
                                scale = 0.65 + 0.35 * bounce(after);
                            } else if (isMerged(row, col)) {
                                scale = 1 + 0.13 * Math.sin(Math.PI * Math.min(1, after));
                            }
                        }
                        drawTile(g, cellX(col), cellY(row), n, scale, 1f);
                    }
                }
            }
        }

        private boolean isMerged(int r, int c) {
            if (animation == null) return false;
            for (C2048.Cell cell : animation.mergedCells) {
                if (cell.row == r && cell.col == c) return true;
            }
            return false;
        }

        private double cellX(int col) { return BOARD_X + PAD + col * (CELL + GAP); }
        private double cellY(int row) { return BOARD_Y + PAD + row * (CELL + GAP); }
        private double lerp(double a, double b, double t) { return a + (b - a) * t; }
        private double bounce(double t) {
            t = Math.min(1, Math.max(0, t));
            return 1 + 0.07 * Math.sin(t * Math.PI) * (1 - t);
        }

        private void drawTile(Graphics2D g, double x, double y, int n, double scale, float alpha) {
            Graphics2D tile = (Graphics2D) g.create();
            tile.setComposite(java.awt.AlphaComposite.getInstance(java.awt.AlphaComposite.SRC_OVER, alpha));
            double sz = CELL * scale;
            double px = x + (CELL - sz) / 2;
            double py = y + (CELL - sz) / 2;
            Color base = color(n);
            round(tile, px, py + 3, sz, sz, 17 * scale, new Color(47, 39, 32, 31));
            round(tile, px, py, sz, sz - 1, 17 * scale, base);
            tile.setColor(new Color(255, 255, 255, n <= 4 ? 62 : 28));
            tile.fill(new RoundRectangle2D.Double(px + 10, py + 6, Math.max(0, sz - 20), 2, 2, 2));
            int digits = String.valueOf(n).length();
            int textSize = digits <= 2 ? 43 : digits == 3 ? 37 : digits == 4 ? 30 : 25;
            if (n >= 1024) textSize -= 1;
            label(tile, String.valueOf(n), px + sz / 2, py + sz / 2 + textSize * 0.36,
                    textSize * scale, Font.BOLD, n >= 8 ? Color.WHITE : INK, true);
            tile.dispose();
        }

        private void drawFooter(Graphics2D g) {
            label(g, "MOVE " + String.format(Locale.US, "%03d", obj.moves), 50, 782, 12, Font.BOLD, MUTED, false);
            label(g, feedback, 520, 782, 12, Font.PLAIN, MUTED, false, true);

            drawButton(g, newGameButton, "새 게임", "R", ACCENT, Color.WHITE, hover == 0, false);
            drawButton(g, undoButton, "되돌리기", "Z", new Color(231, 224, 212), INK, hover == 1, !obj.canUndo());
            drawButton(g, helpButton, "게임 방법", "H", new Color(231, 224, 212), INK, hover == 2, false);

            label(g, "자동 저장  ·  화살표 / WASD로 이동  ·  드래그 가능", 285, 900,
                    12, Font.PLAIN, MUTED, true);
        }

        private void drawButton(Graphics2D g, java.awt.geom.Rectangle2D.Double rect, String name,
                                String shortcut, Color bg, Color fg, boolean highlighted, boolean disabled) {
            Color used = disabled ? new Color(228, 224, 218) : highlighted ? brighten(bg, 11) : bg;
            round(g, rect.x, rect.y + 3, rect.width, rect.height, 16, new Color(55, 52, 45, 20));
            round(g, rect.x, rect.y, rect.width, rect.height, 16, used);
            label(g, name, rect.x + rect.width / 2 - 9, rect.y + 33, 16, Font.BOLD,
                    disabled ? new Color(170, 162, 154) : fg, true);
            label(g, shortcut, rect.x + rect.width - 18, rect.y + 32, 11, Font.BOLD,
                    disabled ? new Color(174, 170, 165) : fg, true);
        }

        private void drawOverlay(Graphics2D g) {
            round(g, BOARD_X, BOARD_Y, BOARD_SIZE, BOARD_SIZE, 26, new Color(35, 40, 43, 193));
            round(g, 83, 375, 404, 373, 26, new Color(255, 253, 247));
            String eyebrow = overlay == HELP ? "QUICK GUIDE" : overlay == WIN ? "MILESTONE UNLOCKED" : "GAME OVER";
            String title = overlay == HELP ? "게임 방법" : overlay == WIN ? "2048 달성!" : "게임 종료";
            String line1 = overlay == HELP ? "같은 숫자를 합쳐 더 큰 타일을 만드세요." :
                    overlay == WIN ? "축하해요. 목표 타일을 완성했어요." : "더 이상 움직일 수 있는 칸이 없어요.";
            String line2 = overlay == HELP ? "방향키 / WASD : 타일 이동" :
                    overlay == WIN ? "계속해서 최고 기록에 도전해 보세요." : "한 수 되돌리거나 새 게임을 시작해 보세요.";
            String line3 = overlay == HELP ? "Z : 되돌리기      R : 다시 시작" : "";

            label(g, eyebrow, 285, 417, 12, Font.BOLD, ACCENT, true);
            label(g, title, 285, 476, 37, Font.BOLD, INK, true);
            label(g, line1, 285, 524, 15, Font.PLAIN, MUTED, true);
            label(g, line2, 285, 559, 14, Font.PLAIN, MUTED, true);
            if (!line3.isEmpty()) label(g, line3, 285, 584, 14, Font.BOLD, INK, true);

            String primary = overlay == HELP ? "이해했어요" : overlay == WIN ? "계속 플레이" : "한 수 되돌리기";
            String secondary = overlay == WIN ? "새 게임 시작" : "다시 시작";
            boolean disabled = overlay == LOST && !obj.canUndo();
            drawOverlayButton(g, overlayPrimary, primary, ACCENT, Color.WHITE, disabled, hover == 3);
            if (overlay != HELP) drawOverlayButton(g, overlaySecondary, secondary,
                    new Color(234, 230, 222), INK, false, hover == 4);
        }

        private void drawOverlayButton(Graphics2D g, java.awt.geom.Rectangle2D.Double r, String text,
                                       Color base, Color fg, boolean disabled, boolean highlighted) {
            Color background = disabled ? new Color(222, 222, 218) : highlighted ? brighten(base, 10) : base;
            round(g, r.x, r.y, r.width, r.height, 13, background);
            label(g, text, r.x + r.width / 2, r.y + r.height / 2 + 6, 17, Font.BOLD,
                    disabled ? MUTED : fg, true);
        }

        private Color brighten(Color c, int amount) {
            return new Color(Math.min(255, c.getRed() + amount),
                    Math.min(255, c.getGreen() + amount), Math.min(255, c.getBlue() + amount));
        }

        private void round(Graphics2D g, double x, double y, double w, double h, double radius, Color color) {
            g.setColor(color);
            g.fill(new RoundRectangle2D.Double(x, y, w, h, radius * 2, radius * 2));
        }

        private void label(Graphics2D g, String value, double x, double baseline, double size,
                           int weight, Color color, boolean centered) {
            label(g, value, x, baseline, size, weight, color, centered, false);
        }

        private void label(Graphics2D g, String value, double x, double baseline, double size,
                           int weight, Color color, boolean centered, boolean right) {
            Font f = new Font(FONT, weight, Math.max(7, (int) Math.round(size)));
            g.setFont(f);
            g.setColor(color);
            FontMetrics fm = g.getFontMetrics();
            float left = (float) x;
            if (centered) left -= fm.stringWidth(value) / 2.0f;
            if (right) left -= fm.stringWidth(value);
            g.drawString(value, left, (float) baseline);
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new C2048Player());
    }
}
```
https://sites.google.com/view/oop-java-hw15-c2048/%ED%99%88

public class LoopExamples {

    public static void main(String[] args) {

        // 1. Basic for loop
        System.out.println("For Loop:");
        for (int i = 1; i <= 5; i++) {
            System.out.println("Count: " + i);
        }

        // 2. While loop
        System.out.println("\nWhile Loop:");
        int x = 1;
        while (x <= 5) {
            System.out.println("Value: " + x);
            x++;
        }

        // 3. Do-while loop
        System.out.println("\nDo-While Loop:");
        int y = 1;
        do {
            System.out.println("Number: " + y);
            y++;
        } while (y <= 5);

        // 4. Enhanced for loop
        System.out.println("\nEnhanced For Loop:");
        int[] nums = {2, 4, 6, 8, 10};
        for (int n : nums) {
            System.out.println("Item: " + n);
        }

        // 5. Nested loops
        System.out.println("\nNested Loops:");
        for (int row = 1; row <= 3; row++) {
            for (int col = 1; col <= 3; col++) {
                System.out.print("(" + row + "," + col + ") ");
            }
            System.out.println();
        }

        // 6. Loop with 'break' and 'continue'
        System.out.println("\nBreak and Continue:");
        for (int i = 1; i <= 10; i++) {
            if (i == 4) continue;
            if (i == 8) break;
            System.out.println("i = " + i);
        }
    }
}
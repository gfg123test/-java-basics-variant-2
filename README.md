# -java-basics-variant-2
public class TemperatureMonitor {
    public static void main(String[] args) {
        int[] temperatures = {65, 72, 78, 82, 79, 85, 90, 76, 74, 81};   
        int sum = 0;
        int criticalThreshold = 80;
        for (int i = 0; i < temperatures.length; i++) {
            int currentTemp = temperatures[i];
            sum += currentTemp; 
             (i + 1, так как минуты считаем с 1, а не с 0)
            if (currentTemp > criticalThreshold) {
                System.out.println("ТРЕВОГА! На " + (i + 1) + "-й минуте зафиксирована критическая температура: " + currentTemp + "°C");
            }
        }
        double averageTemp = (double) sum / temperatures.length;
        System.out.println("--------------------------------------------------");
        System.out.printf("Средняя температура за весь период: %.1f°C%n", averageTemp);
    }
}

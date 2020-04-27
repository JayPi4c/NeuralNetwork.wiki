### xOR

A real quick example of the neural network can be seen in the case of the xOR-Problem. The following code describes a way way to visualize the Neural Network through the process of learning the exclusice or.

```java
public class Test {

	static NeuralNetwork nn;

	static ImagePanel panel;

	public static void main(String args[]) {
		nn = new NeuralNetwork(0.1, 2, 1, 10);
		SwingUtilities.invokeLater(new Runnable() {

			@Override
			public void run() {

				JFrame f = new JFrame("xOR");
				panel = new ImagePanel(640, 480);
				panel.setPic(nn.getSchemeImage());
				f.add(panel);
				f.pack();
				f.setVisible(true);
				f.setLocationRelativeTo(null);
				f.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
			}
		});
		start();
	}

	static double[][] targets = new double[][] { { 0, 0, 0 }, { 0, 1, 1 }, { 1, 0, 1 }, { 1, 1, 0 } };
	static long counter = 0;

	static void start() {
		Timer timer = new Timer(0, new ActionListener() {
			@Override
			public void actionPerformed(ActionEvent e) {
				int rand = (int) (Math.random() * targets.length);
				nn.train(new double[][] { { targets[rand][0], targets[rand][1] } },
						new double[][] { { targets[rand][2] } });

				// panel.setPic(nn.getSchemeImage()); // comment in to see the real process of the learning (much slower)

				if (++counter % 1000 == 0) {
					panel.setPic(nn.getSchemeImage()); // comment out and comment in the line above to see the network evolve really precise.
					final int testSize = 500;
					int correct = 0;

					for (int i = 0; i < testSize; i++) {
						int r = (int) (Math.random() * targets.length);
						double val = nn.query(new double[][] { { targets[r][0], targets[r][1] } }).toArray()[0][0];
						if (Math.abs(val - targets[r][2]) < 0.01) {
							correct++;
						}
					}
					if (correct == testSize) {
						System.out.println("Got to perfection with " + counter + " samples!");
						((Timer) e.getSource()).stop();
					}
					panel.setAccuracy((double) correct / (double) testSize);
				}
				if (counter % 10000 == 0)
					System.out.println(counter + " samples done!");

			}

		});
		timer.start();
	}
}
```
To be able to plot and compile the code, the following class is needed as well:

```java
class ImagePanel extends JPanel {

	private static final long serialVersionUID = 1L;
	private BufferedImage buffImg = null;
	private double accuracy = 0;

	public ImagePanel(int width, int height) {
		setPreferredSize(new Dimension(width, height));
	}

	void setPic(BufferedImage img) {
		buffImg = img;
		repaint();
	}

	void setAccuracy(double acc) {
		this.accuracy = acc;
	}

	@Override
	protected void paintComponent(Graphics g) {
		super.paintComponent(g);
		g.drawImage(this.buffImg, 0, 0, null);
		g.drawString("Accuracy: " + accuracy * 100 + "%", 10, 30);
	}
}
```

After adding the needed imports and running the code one can see results like this:
![result](https://user-images.githubusercontent.com/32594337/80353948-5e6de400-8876-11ea-9423-e0d8eaaca61c.png)

This particular example in my case needed 410000 samples to get to 100% accuracy. Adjustments in the number of neurons or the learningrate might have a huge impact on the time needed to get to that accuracy. So it's most likely that there are much better arrangements that get much faster to better results. But nonetheless I'm pretty happy with what it turns out to become.

With a target of 0.05 difference in the accuracy test and 20 hidden neurons I got 100% accuracy with 43000 samples:
![result](https://user-images.githubusercontent.com/32594337/80356369-a93d2b00-8879-11ea-884b-a1166f5b45ec.png)

With a target of 0.01 difference in the accuracy test and 20 hidden neurons I got 100% accuracy with 294000 samples:
![result](https://user-images.githubusercontent.com/32594337/80358268-6c266800-887c-11ea-8d42-76a23a771fc9.png)

And last but not least using a Neural Network with two hidden layers speeds out the classic once really easy. With a target of 0.01 difference in the accuracy test and 5 and 3 hidden neurons in the layers, I got 100% accuracy with 86000 samples:
![result](https://user-images.githubusercontent.com/32594337/80376458-211b4d80-889a-11ea-9772-cdf39a630910.png)
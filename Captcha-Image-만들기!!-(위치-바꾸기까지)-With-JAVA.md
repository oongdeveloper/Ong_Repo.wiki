import java.awt.FlowLayout;
import java.awt.Font;
import java.awt.GradientPaint;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.image.BufferedImage;
import java.io.File;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.Random;
import java.awt.Color;

import javax.imageio.ImageIO;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;

import nl.captcha.Captcha;
import nl.captcha.Captcha.Builder;
import nl.captcha.backgrounds.GradiatedBackgroundProducer;
import nl.captcha.backgrounds.FlatColorBackgroundProducer;
import nl.captcha.gimpy.DropShadowGimpyRenderer;
import nl.captcha.gimpy.FishEyeGimpyRenderer;
import nl.captcha.gimpy.StretchGimpyRenderer;
import nl.captcha.noise.StraightLineNoiseProducer;
import nl.captcha.text.producer.ChineseTextProducer;
import nl.captcha.text.producer.DefaultTextProducer;
import nl.captcha.text.renderer.DefaultWordRenderer;

public class Generate_Captcha {

		private static final char[] DEFAULT_CHARS = new char[] { 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I','J', 'K', 'L','M', 'N','O', 'P', 'Q' ,'R',
								'S','T','U','V', 'W', 'X', 'Y', 'Z','1','2', '3', '4', '5', '6', '7', '8','9' };
	
		private static final List<java.awt.Color> textColors = Arrays.asList(Color.BLACK, Color.BLUE, Color.RED);
		private static final List<java.awt.Font> textFonts = Arrays.asList(new Font("Arial", Font.BOLD, 40));
		//private static final char[] FONT_FILE = new Font("","veramono.ttf")
		
		public static void main(String[] args) throws IOException {
			// TODO Auto-generated method stub // Required! Always! lol
			//img2ds("D/Eclipse/solver_data/train_data/",50000);
			//img2ds("D/Eclipse/solver_data/valid_data/",20000);
			//img2ds("D/Eclipse/solver_data/test_data/",10);
			//img2ds("D:/Eclipse/solver_data/test_data",10);
			
			//img2ds("../solver/data/test_data/",1000);
			
			for(int i=0; i<5000;i++){
				//generate_img("D:/Eclipse/solver_data/test_data");
				generate_img("D:/Eclipse/solving_captchas_code_examples/solving_captchas_code_examples/test_data");
				System.out.println(i);
			}
		}
		
		
		public static void generate_img(String dir) throws IOException
		{
				int width = 150;
		        int height = 50;
		        List arrayList = new ArrayList();
		        String capcode = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
		        for (int i = 1; i < capcode.length() - 1; i++) {
		            arrayList.add(capcode.charAt(i));
		        }
		        Collections.shuffle(arrayList);
		        Iterator itr = arrayList.iterator();
		        String s = "";
		        String s2 = "";
		        Object obj;
		        while (itr.hasNext()) {
		            obj = itr.next();
		            s = obj.toString();
		            s2 = s2 + s;
		        }
		        String s1 = s2.substring(0, 6);
		        char[] s3 = s1.toCharArray();
		        BufferedImage bufferedImage = new BufferedImage(width, height, BufferedImage.TYPE_INT_RGB);
		        Graphics2D g2d = bufferedImage.createGraphics();
		        Font font = new Font("Georgia", Font.BOLD, 14);
		        g2d.setFont(font);
		        RenderingHints rh = new RenderingHints(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
		        rh.put(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);
		        g2d.setRenderingHints(rh);
		        //GradientPaint gp = new GradientPaint(0, 0, Color.red, 0, height / 2, Color.black, true);
		        GradientPaint gp = new GradientPaint(0, 0, Color.white,0, height / 2, Color.white);
		        g2d.setPaint(gp);
		        g2d.fillRect(0, 0, width, height);
		        /*
		        int R = new Random().nextInt(255);
		        int G = new Random().nextInt(255);
		        int B = new Random().nextInt(255);
		        */
		        g2d.setColor(new Color(255, 153, 0));
		        Random r = new Random();
		        int index = Math.abs(r.nextInt()) % 5;
		        String captcha = String.copyValueOf(s3);
		        
		        int x = 0;
		        int y = 0;
		        int char_width = 0;
		        String filename ="";
		        for (int i = 0; i < s3.length; i++) {
		           // x += 12 + (Math.abs(r.nextInt()) % 15);
		            
		        	char_width = 12 + (Math.abs(r.nextInt()) % 15);
		        	if(char_width < 17)
		        		char_width = 18;
		        	
		            x += char_width;
		            
		            y = 20 + Math.abs(r.nextInt()) % 20;
		            g2d.drawChars(s3, i, 1, x, y);
		
		            //g2d.drawChars(s3, i, 1, a,20);
		            
		            //img2file(dir+"/"+cap.getAnswer()+".png",cap.getImage());
		            //filename = dir+"/"+s3+".png";
			        filename += s3[i];
		        }
		        g2d.dispose();
		        System.out.println(filename);
		        ImageIO.write(bufferedImage, "png", new File(dir+"/"+filename+".png"));
		       // ImageIO.write(bufferedImage, "png", os);
		}
	
		public static void img2ds(String dir, int N) throws IOException
		{
			Color c=new Color(1f,0f,0f,.0f);
			for(int i=1;i<=N;i++)
			{
				if(i%100==0)System.out.println(i+","+N);
				Captcha cap = new Captcha.Builder(150, 50)
				     .addText(new DefaultTextProducer(6,DEFAULT_CHARS), new DefaultWordRenderer(textColors, textFonts))
				     .addBackground(/*new GradiatedBackgroundProducer()*/)
				     .gimp(new FishEyeGimpyRenderer(c, c))
				     .build();
				img2file(dir+"/"+cap.getAnswer()+".png",cap.getImage());

			}
			System.out.println("End!!");
		}
	
		public static void img2disp(BufferedImage img)
		{
	
			JFrame frame = new JFrame();
			frame.getContentPane().setLayout(new FlowLayout());
			frame.getContentPane().add(new JLabel(new ImageIcon(img)));
			frame.pack();
			frame.setVisible(true);
		}
	
		public static void img2file(String fileName, BufferedImage img) throws IOException
		{
			ImageIO.write(img, "png", new File(fileName));
	
		}
	
}

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.apache.http.HttpEntity;
import org.apache.http.HttpResponse;
import org.apache.http.client.HttpClient;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.client.protocol.ClientContext;
import org.apache.http.cookie.Cookie;
import org.apache.http.impl.client.BasicCookieStore;
import org.apache.http.impl.client.DefaultHttpClient;
import org.apache.http.impl.client.HttpClientBuilder;
import org.apache.http.impl.cookie.BasicClientCookie;
import org.apache.http.message.BasicNameValuePair;
import org.jsoup.Connection;
import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.select.Elements;


public class Ong_Scrapper {	
	
	//private static DefaultHttpClient httpclient = new DefaultHttpClient();
	private static HttpClient httpclient = HttpClientBuilder.create().build();
	private static Map<String, String> loginCookie ;
	
	public static void main(String[] agrs) throws InterruptedException {

			//https://nid.naver.com/nidlogin.login?mode=form&url=https%3A%2F%2Fwww.naver.com
		
			String connUrl = "https://secure-kr.uniqlo.com/member/doLogin.lecs";
			//String connUrl = "https://secure-kr.uniqlo.com/login/getRestAccountCheckAjax.lecs";
			
			Document doc = httpPostURLByJSoup(connUrl, "https://store-kr.uniqlo.com/display/displayShop.lecs?storeNo=83&siteNo=50706&displayNo=NQ1A13A07&displayMallNo=NQ1&utm_source=google&utm_medium=pc_keyword&utm_term=%EC%9C%A0%EB%8B%88%ED%81%B4%EB%A1%9C&utm_campaign=google_kw&cafe_mkt=google_kw&stonType=P&FROM=www");
			
			//connUrl = "https://secure-kr.uniqlo.com/member/doLogin.lecs";
			
			//doc = httpPostURLByJSoup(connUrl, "https://store-kr.uniqlo.com/display/displayShop.lecs?storeNo=83&siteNo=50706&displayNo=NQ1A13A07&displayMallNo=NQ1&utm_source=google&utm_medium=pc_keyword&utm_term=%EC%9C%A0%EB%8B%88%ED%81%B4%EB%A1%9C&utm_campaign=google_kw&cafe_mkt=google_kw&stonType=P&FROM=www");
			
			Thread.sleep(1000);
			try {
				doc = Jsoup.connect("https://secure-kr.uniqlo.com/mypage/mypage.lecs?tracking=header_mypage")
						.userAgent("Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36")
						//.timeout(3000)
						.header("Referer", "https://store-kr.uniqlo.com/display/displayShop.lecs?storeNo=83&siteNo=50706&displayNo=NQ1A13A07&displayMallNo=NQ1&utm_source=google&utm_medium=pc_keyword&utm_term=%EC%9C%A0%EB%8B%88%ED%81%B4%EB%A1%9C&utm_campaign=google_kw&cafe_mkt=google_kw&stonType=P")
						.header("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8")
						.header("Accept-Language", "ko-KR,ko;q=0.8,en-US;q=0.6,en;q=0.4")
						.header("Connection", "keep-alive")
						.header("Host", "secure-kr.uniqlo.com")
						.cookies(loginCookie) // 위에서 얻은 '로그인 된' 쿠키
						.get();	
				
				//doc = response.parse();
			} catch (IOException e) {
				e.printStackTrace();
			}
//			
//			//Elements elem = doc.select("ul.navUtil img");
//			
			System.out.println(doc);

/*			Document doc;
			try {
				doc = Jsoup.connect(connUrl).get();
				//Elements elem = doc.select("");

				//System.out.println(elem);
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
*/			
	}
	
	/** HTML 접속 관련 */
	public static BasicCookieStore getCookieStore(List<Cookie> cookies) {

		BasicCookieStore cs = new BasicCookieStore();
		for (int c = 0; c < cookies.size(); c++) {
			BasicClientCookie cookie = (BasicClientCookie) cookies.get(c);
			cs.addCookie(cookie);
		}
		return cs;
	}
	
	protected static String httpPostURL(String targetURL, ArrayList<BasicNameValuePair> params) {

		InputStream is = null;
		BufferedReader br = null;
		String str = "";
		StringBuffer msgBuffer = new StringBuffer(4 * 1024);
		try {
			HttpPost post = new HttpPost(targetURL);
			post.setHeader("User-Agent", "Mozilla/5.0 (Windows NT 6.1; WOW64; rv:50.0) Gecko/20100101 Firefox/50.0");
			post.setHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8");
			post.setHeader("Content-Type", "application/x-www-form-urlencoded");
			post.setHeader("Connection", "keep-alive");

			UrlEncodedFormEntity formEntiry = new UrlEncodedFormEntity(params);
			post.setEntity(formEntiry);

			HttpResponse response = httpclient.execute(post);

			HttpEntity entity = response.getEntity();
			if (entity != null) {
				is = entity.getContent();
				br = new BufferedReader(new InputStreamReader(is, "utf-8"));
				while ((str = br.readLine()) != null) {
					// System.out.println(str);
					msgBuffer.append(str);
				}
//				entity.consumeContent();
//				List<Cookie> cookies = httpclient.getCookieStore().getCookies();
//				if (cookies.isEmpty()) {
//					// System.out.println("None");
//				} else {
//					for (int i = 0; i < cookies.size(); i++) {
//						// System.out.println("- " + cookies.get(i).toString());
//					}
//					BasicCookieStore lCS = getCookieStore(cookies);
//					httpclient.setCookieStore(lCS); 
//					//localContext.setAttribute(ClientContext.COOKIE_STORE, lCS);
//				}
			}
		} catch (Exception e) {
			try {
				is.close();
				br.close();
			} catch (Exception ex) {
			}
		} finally {
			try {
				if (is != null)
					is.close();
			} catch (Exception e) {
		
			}
			try {
				if (br != null)
					br.close();
			} catch (Exception e) {
			
			}
		}

		return msgBuffer.toString();
	}
	
	protected static Document httpPostURLByJSoup(String targetURL, String referer) {

		InputStream is = null;
		BufferedReader br = null;
		String str = "";
		
		StringBuffer msgBuffer = new StringBuffer(4 * 1024);
		
		// 전송할 폼 데이터
		Map<String, String> data = new HashMap();
		data.put("loginId", "dhdwotjd@gmail.com");
		data.put("password", "mooni%4818");
		//data.put("password", "mooni%");
		data.put("returnUrl", "https://store-kr.uniqlo.com/display/displayShop.lecs?storeNo=83&siteNo=50706&displayNo=NQ1A13A07&displayMallNo=NQ1&stonType=P&FROM=www");
		data.put("opentype", "P");
		data.put("lpsYn", "Y");
				
			String userAgent = "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36";
			Document doc = new Document("");
			try {
				Connection.Response response = Jsoup.connect(targetURL)
				        .userAgent(userAgent)
				        //.timeout(1000)
				        //.header("Origin", targetURL)
				        .header("Referer", referer)
				        .header("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8")
				        .header("Accept-Language", "ko-KR,ko;q=0.8,en-US;q=0.6,en;q=0.4")
				        .data(data)
				        .method(Connection.Method.POST)
				        .execute();
				
				loginCookie = response.cookies();
				
				doc = response.parse();
				
				//response.
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
			System.out.println(loginCookie);
			System.out.println(doc);
		return doc ;
	}
	
	
	protected static String httpGetURL(String targetURL, String referer) {

		InputStream is = null;
		BufferedReader br = null;
		String str = "";

		StringBuffer msgBuffer = new StringBuffer(4 * 1024);
		try {
			HttpGet httpget = new HttpGet(targetURL);
			httpget.setHeader("Host", "www.google.co.kr");
			httpget.setHeader("User-Agent", "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36");
			httpget.setHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8");
			httpget.setHeader("Accept-Language", "ko-KR,ko;q=0.8,en-US;q=0.5,en;q=0.3");
			httpget.setHeader("Referer", referer);

			HttpResponse response = httpclient.execute(httpget);
			HttpEntity entity = response.getEntity();

			if (entity != null) {
				is = entity.getContent();
				br = new BufferedReader(new InputStreamReader(is, "UTF-8"));
				while ((str = br.readLine()) != null) {
					// System.out.println(str);
					msgBuffer.append(str);
				}
				//entity.consumeContent();
				//List<Cookie> cookies = httpclient.getCookieStore().getCookies();
				//if (cookies.isEmpty()) {
					//-- System.out.println("None");
				//} else {
				//	for (int i = 0; i < cookies.size(); i++) {
						//-- System.out.println("- " + cookies.get(i).toString());
				//	}
				//	BasicCookieStore lCS = getCookieStore(cookies);
				//	httpclient.setCookieStore(lCS);
				//	//localContext.setAttribute(ClientContext.COOKIE_STORE, lCS);
				//}
			}
		} catch (Exception e) {
			
			try {
				is.close();
				br.close();
			} catch (Exception ex) {
			
			}
		}

		return msgBuffer.toString();
	}

}

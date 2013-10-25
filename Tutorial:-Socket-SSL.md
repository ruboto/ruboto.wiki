`package YOUR PACKAGE;
 
import java.io.DataInputStream;
import java.io.InputStream;
import java.net.URL;
import java.security.KeyStore;
import javax.net.ssl.HttpsURLConnection;
import javax.net.ssl.SSLContext;
import javax.net.ssl.TrustManagerFactory;
import android.content.Context;
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.Socket;
import java.security.KeyStore;
import javax.net.ssl.SSLSocket;
import org.apache.http.conn.ssl.SSLSocketFactory;
import android.content.Context;
import br.com.planobe.socketssl.MySSLSocketFactory;
import javax.net.ssl.TrustManagerFactory;
import javax.net.ssl.SSLContext;
 
 
public class RequestHTTPS {
	
	private SSLContext SSLcontext;
	private char keystorepass[] = "YOUR PASSWORD FROM STEP 3".toCharArray();
	private Context context;
	
	public RequestHTTPS(Context context_){
		this.context = context_;
	}
	
	public void start(int ClientRAW){
		try{
			KeyStore ks = KeyStore.getInstance("BKS");
			InputStream keyin = context.getResources().openRawResource(ClientRAW);
			ks.load(keyin,keystorepass);
			
			// Create a TrustManager that trusts the CAs in our KeyStore
			String tmfAlgorithm = TrustManagerFactory.getDefaultAlgorithm();
			TrustManagerFactory tmf = TrustManagerFactory.getInstance(tmfAlgorithm);
			tmf.init(ks);
 
			// Create an SSLContext that uses our TrustManager
			SSLContext SSLcontext = SSLContext.getInstance("TLS");
			SSLcontext.init(null, tmf.getTrustManagers(), null);
			setSSLcontext(SSLcontext);
			
		} catch (Exception e){
			System.out.println("================== " + e + " ===================");
		}
	}
	
	private void setSSLcontext(SSLContext sSLcontext) {
		this.SSLcontext = sSLcontext;
	}
	
	public String GET(String GetUrl){
		//Receive data from server
		String messagebuffer = "";
		int ch;
		//GET
		// Tell the URLConnection to use a SocketFactory from our SSLContext
		try {
			URL url = new URL(GetUrl);
			HttpsURLConnection urlConnection = (HttpsURLConnection)url.openConnection();
			urlConnection.setSSLSocketFactory(this.SSLcontext.getSocketFactory());
			InputStream input = urlConnection.getInputStream();
			DataInputStream dis = new DataInputStream(input);
			while ((ch = dis.read()) != -1) {
				messagebuffer += (char)ch;
			}
			return messagebuffer;
			
		} catch (Exception e) {
			System.out.println("================== " + e + " ===================");
		}
		return null;
	}
	
}`
import java.io.BufferedReader;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.MalformedURLException;
import java.net.URL;
import java.net.URLConnection;
import java.util.Calendar;

public class ObtenerFicheros {

	public static void main(String[] args) {
		String nextLine;
		URL url = null;
		URLConnection urlConn = null;
		InputStreamReader inStream = null;
		BufferedReader buff = null;
		
		String newline = System.getProperty("line.separator");

		
		try {
			
			String[] urls=new String[49];
			String[] nombrefich=new String[49];
			
			
			                              
			urls[0]="http://liveonsat.com/los.soc_friend_intl_ALL.php";
			nombrefich[0]="amistosos";
			urls[1]="http://liveonsat.com/los.soc_int_M_ALL.php";
			nombrefich[1]="todosint";
			urls[26]="http://liveonsat.com/los.soc_female_ALL.php";
			nombrefich[26]="todoswomen";
			
			urls[27]="http://liveonsat.com/los.soc_int_M_euro2016.php";
			nombrefich[27]="eurocopa";
			urls[2]="http://liveonsat.com/los.soc_int_UEFA_CL.php";
			nombrefich[2]="champion";     
			urls[3]="http://liveonsat.com/los.soc_int_UEFA_europa.php";
			nombrefich[3]="europaleague";

			urls[4]="http://liveonsat.com/los.soc_e_spain_ALL.php";
			nombrefich[4]="esp";
			urls[5]="http://liveonsat.com/los.soc_br_eng_ALL.php";
			nombrefich[5]="uk";
			urls[6]="http://liveonsat.com/los.soc_e_portugal_ALL.php";
			nombrefich[6]="por";
			urls[7]="http://liveonsat.com/los.soc_e_germany_ALL.php";
			nombrefich[7]="ger";
			urls[8]="http://liveonsat.com/los.soc_e_netherlands_ALL.php";
			nombrefich[8]="ned";
			urls[9]="http://liveonsat.com/los.soc_e_italy_ALL.php";
			nombrefich[9]="ita";
			urls[10]="http://liveonsat.com/los.soc_e_france_ALL.php";
			nombrefich[10]="fra";
			urls[11]="http://liveonsat.com/los.soc_ee_poland_ALL.php";
			nombrefich[11]="pol";
			urls[12]="http://liveonsat.com/los.soc_med_gre_cyp.php";
			nombrefich[12]="gre";
			urls[13]="http://liveonsat.com/los.soc_e_austria_ALL.php";
			nombrefich[13]="aut";
			urls[14]="http://liveonsat.com/los.soc_ee_russia_ALL.php";
			nombrefich[14]="rus";
			urls[15]="http://liveonsat.com/los.soc_med_turkey.php";
			nombrefich[15]="tur";
			
			urls[28]="http://liveonsat.com/los.soc_americas_ALL.php";
			nombrefich[28]="allamericas";
			urls[29]="http://liveonsat.com/los.soc_am_concacaf_club_ALL.php";
			nombrefich[29]="concacaf";
			urls[30]="http://liveonsat.com/los.soc_am_conmebol_copa_ALL.php";
			nombrefich[30]="conmebol";
			
			urls[19]="http://liveonsat.com/los.soc_americas_MLS.php";
			nombrefich[19]="mls";
			urls[16]="http://liveonsat.com/los.soc_americas_ARG.php";
			nombrefich[16]="arg";
			urls[17]="http://liveonsat.com/los.soc_americas_BRA.php";
			nombrefich[17]="bra";
			urls[31]="http://liveonsat.com/los.soc_americas_COL.php";
			nombrefich[31]="col";
			urls[18]="http://liveonsat.com/los.soc_americas_MEX.php";
			nombrefich[18]="mex";
			
			
			urls[41]="http://liveonsat.com/los.soc_africa_asia_club_ALL.php";
			nombrefich[41]="asiafrica";
			urls[32]="http://liveonsat.com/los.soc_asia_INT_club_cup.php";
			nombrefich[32]="afc";
			urls[33]="http://liveonsat.com/los.soc_africa_INT_club_cup.php";
			nombrefich[33]="caf";
			urls[34]="http://liveonsat.com/los.soc_asia_australia.php";
			nombrefich[34]="australia";
			urls[35]="http://liveonsat.com/los.soc_asia_china.php";
			nombrefich[35]="china";
			urls[36]="http://liveonsat.com/los.soc_asia_japan.php";
			nombrefich[36]="japon";
			urls[37]="http://liveonsat.com/los.soc_africa_morocco.php";
			nombrefich[37]="marruecos";
			urls[38]="http://liveonsat.com/los.soc_asia_ksa.php";
			nombrefich[38]="arabia";
			urls[39]="http://liveonsat.com/los.soc_africa_southA.php";
			nombrefich[39]="africasur";
			urls[40]="http://liveonsat.com/los.soc_asia_southK.php";
			nombrefich[40]="coreasur";
			
			

			urls[20]="http://liveonsat.com/los.US_basketball.php";
			nombrefich[20]="nba";
			urls[21]="http://liveonsat.com/los.other_basketball.php";
			nombrefich[21]="fiba";
			urls[22]="http://liveonsat.com/los.other_boxing.php";
			nombrefich[22]="boxing";
			urls[23]="http://liveonsat.com/los.other_rugby_L.php";
			nombrefich[23]="nfl";
			urls[24]="http://liveonsat.com/los.other_rugby_U.php";
			nombrefich[24]="rugbyu";
			urls[25]="http://liveonsat.com/los.other_motor.php";
			nombrefich[25]="formula";
			
			urls[42]="http://liveonsat.com/los.soc_ee_russia_ALL.php";
			nombrefich[42]="urusk";
			
			Calendar fecha = Calendar.getInstance();
			for (int i = 43; i < 49; i++) {
				int anio = fecha.get(Calendar.YEAR);
		        int mes = fecha.get(Calendar.MONTH);
		        int dia = fecha.get(Calendar.DAY_OF_MONTH);
		        
		        String sDia=null;
		        if (dia<=9){
		        	sDia="0" + dia;
		        }else{
		        	sDia=String.valueOf(dia);
		        }
		        
		        mes++;
		        String sMes=null;
		        if (mes<=9){
		        	sMes="0" + mes;
		        }else{
		        	sMes=String.valueOf(mes);
		        }
		        	
		        
		        String titulo = sDia +  sMes + anio;
		        
		        urls[i]="http://liveonsat.com/daily.php?start_dd=" + sDia + 
		        		 "&start_mm=" + sMes + 
		        		 "&start_yyyy=" + anio + 
		        		 "&end_dd=" + sDia + 
		        		 "&end_mm=" + sMes + 
		        		 "&end_yyyy=" + anio; 
		        
		        nombrefich[i]=titulo;
		        
		        fecha.add(Calendar.DATE, 1);
				
			}
			
			
			for (int i=0;i<urls.length;i++){
				url = new URL(urls[i]);
				
				urlConn = url.openConnection();
				String encoding = urlConn.getContentEncoding();
	            if(encoding == null)
	                encoding = "UTF-8";
				
				inStream = new InputStreamReader(urlConn.getInputStream(),encoding);
				
				buff = new BufferedReader(inStream);
				
				StringBuffer strbuf = new StringBuffer();
				while (true) {
					nextLine = buff.readLine();
					if (nextLine != null) {
					
						strbuf.append(nextLine + newline);
						
					} else {
						break;
					}
				}
				String curDir = "C:/FicherosSLS/";
				writeToFile(curDir +  nombrefich[i] + ".txt" , strbuf);
				
				buff=null;
				url=null;
				nextLine=null;
				
			}
			
			System.out.print("Terminé.");
			
			
		}

		catch (MalformedURLException e) {
			System.out.println("Please check the URL:" + e.toString());
		}

		catch (IOException e1) {
			System.out.println("Can't read  from the Internet: "
					+ e1.toString());
		}

	}

	public static void writeToFile(String pFilename, StringBuffer pData)
			throws IOException {
		OutputStreamWriter out = new OutputStreamWriter(new FileOutputStream(pFilename), "ISO-8859-1");
		out.write(pData.toString());
		out.flush();
		out.close();
	}

}

import java.io.*;
import java.net.*;
import java.sql.*;
public class SCServer
{
public static void main(String args[])throws Exception
{
InetAddress lclhost;
lclhost=InetAddress.getLocalHost();
long maxtime,skewtime,datatime;
String maxtimestr,skewtimestr;
BufferedReader br;
ClntServer ser=new ClntServer(lclhost);
System.out.println("Enter the maximum time");
br = new BufferedReader(new InputStreamReader(System.in));
maxtimestr=br.readLine();
System.out.println("Enter the maximum skew time");
br = new BufferedReader(new InputStreamReader(System.in));
skewtimestr=br.readLine();
maxtime=Long.parseLong(maxtimestr);
skewtime=Long.parseLong(skewtimestr);
while(true)
{
datatime = System.currentTimeMillis();
long G = datatime-maxtime-skewtime;
System.out.println("G ="+G);
ser.setTimeStamp(new Timestamp(G));
ser.recPort(8001);
ser.recData();
}
}
}
class ClntServer
{
InetAddress lclhost;
int recport;
Timestamp obtmp;
ClntServer(InetAddress lclhost)
{
this.lclhost = lclhost;
}
void recPort(int recport)
{
this.recport = recport;
}
void setTimeStamp(Timestamp obtmp)
{
this.obtmp = obtmp;
}
void recData()throws Exception
{
String msgstr="";
DatagramSocket ds;
DatagramPacket dp;
BufferedReader br;
byte buf[] = new byte[256];
ds = new DatagramSocket(recport);
dp = new DatagramPacket(buf,buf.length);
ds.receive(dp);
ds.close();
msgstr = new String(dp.getData(),0,dp.getLength());
System.out.println(msgstr);
Timestamp obtmp = new Timestamp(Long.parseLong(msgstr));
if(this.obtmp.before(obtmp) == true)
{
System.out.println("The Message is accepted");
}
else
{
System.out.println("The Message is rejected");
}
}
}

import java.io.*;
import java.net.*;
public class SCClient
{
public static void main(String args[])throws Exception
{
InetAddress lclhost;
lclhost=InetAddress.getLocalHost();
while(true)
{
Client cntl=new Client(lclhost);
cntl.sendPort(9001);
cntl.sendData();
}
}
}
class Client
{
InetAddress lclhost;
int senport;
Client(InetAddress lclhost)
{
this.lclhost=lclhost;
}
void sendPort(int senport)
{
this.senport=senport;
}
void sendData()throws Exception
{
DatagramPacket dp;
DatagramSocket ds;
BufferedReader br;
br=new BufferedReader(new InputStreamReader(System.in));
System.out.println("Enter the data");
String str=br.readLine();
ds = new DatagramSocket(senport);
dp = new DatagramPacket(str.getBytes(),str.length(),lclhost,senport-1000);
ds.send(dp);
ds.close();
}
}
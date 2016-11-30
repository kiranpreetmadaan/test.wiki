TestBase:

package com.qtpselenium.base;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.util.Hashtable;
import java.util.Iterator;
import java.util.List;
import java.util.Properties;
import java.util.Set;
import java.util.concurrent.TimeUnit;


import org.apache.commons.io.FileUtils;
import org.apache.log4j.Logger;
import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.ie.InternetExplorerDriver;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.Assert;

import com.qtpselenium.util.ErrorUtil;
import com.qtpselenium.util.Xls_Reader;

public class TestBase {
	public static Logger APP_LOGS=null;
	public static Properties CONFIG=null;
	public static Properties OR=null;
	public static Xls_Reader suiteXls=null;
	public static Xls_Reader PreRequisites=null;
	public static Xls_Reader Data_Entry_Test_Cases=null;
	public static Xls_Reader programupload=null;
	public static Xls_Reader dataentrystudents=null;
	public static boolean isInitalized=false;
	public static boolean isBrowserOpened=false;
	public static Hashtable<String,String> sessionData = new Hashtable<String,String>();
	public static WebDriver driver =null;
	
	
	// initializing the Tests
	public void initialize() throws Exception{
		// logs
		if(!isInitalized){
		APP_LOGS = Logger.getLogger("devpinoyLogger");
		// config
		APP_LOGS.debug("Loading Property files");
		CONFIG = new Properties();
		FileInputStream ip = new FileInputStream(System.getProperty("user.dir")+"//src//com//qtpselenium//config/config.properties");
		CONFIG.load(ip);
			
		OR = new Properties();
		ip = new FileInputStream(System.getProperty("user.dir")+"//src//com//qtpselenium//config/OR.properties");
		OR.load(ip);
		APP_LOGS.debug("Loaded Property files successfully");
		APP_LOGS.debug("Loading XLS Files");

		// xls file
		PreRequisites = new Xls_Reader(System.getProperty("user.dir")+"//src//com//qtpselenium//xls//PreRequisites.xlsx");
		Data_Entry_Test_Cases = new Xls_Reader(System.getProperty("user.dir")+"//src//com//qtpselenium//xls//Data_Entry_Test_Cases.xlsx");
		suiteXls = new Xls_Reader(System.getProperty("user.dir")+"\\src\\com\\qtpselenium\\xls\\Suite.xlsx");
		programupload = new Xls_Reader(System.getProperty("user.dir")+"\\src\\com\\qtpselenium\\xls\\ProgramUpload.xlsx");
		dataentrystudents=new Xls_Reader(System.getProperty("user.dir")+"\\src\\com\\qtpselenium\\xls\\data entry students.xlsx");
		APP_LOGS.debug("Loaded XLS Files successfully");
		isInitalized=true;
		}
		
	
	}
	// Webdriver
	// open a browser if its not opened
	public void openBrowser(){
	if(!isBrowserOpened)
	{
		if(CONFIG.getProperty("browserType").equals("MOZILLA"))
		     driver = new FirefoxDriver();
		else if (CONFIG.getProperty("browserType").equals("IE"))
			 driver = new InternetExplorerDriver();
		else if (CONFIG.getProperty("browserType").equals("CHROME"))
		{
			System.setProperty("webdriver.chrome.driver", "C:\\selenium\\chromedriver.exe");
			 driver = new ChromeDriver();
		}
		isBrowserOpened=true;
		String waitTime=CONFIG.getProperty("default_implicitWait");
		driver.manage().timeouts().implicitlyWait(Long.parseLong(waitTime), TimeUnit.SECONDS);
	}
		else
		{
			driver.get(CONFIG.getProperty("testSiteName"));
		}

	}
	
	
	
	//Login
	public void Login(String username, String password)
	{
	
	driver.get(CONFIG.getProperty("testSiteName"));
    getObject("loginUsername").sendKeys(username);
    getObject("loginPassword").sendKeys(password);
    getObject("login_button").click();
    try
    {
    getObject("ep_Selection_Dropdown").sendKeys(CONFIG.getProperty("Current_EP"));
    }
    catch (Throwable t)
    {
    	
    }
	}
	
	public void LogOut(){
		
		homepage();
		getObject("logout_button").click();
	    
		}
	// close browser
	public void quitBrowser(){
		driver.quit();
		isBrowserOpened=false;
	}
	
	public void closeBrowser(){
		driver.close();
		isBrowserOpened=false;
	}
	
	public void homepage()
	{
		driver.get(CONFIG.getProperty("testSiteName"));
	}
	// compare titles
	public boolean compareTitle(String expectedVal){
		try{
			Assert.assertEquals(driver.getTitle() , expectedVal   );
			}catch(Throwable t){
				ErrorUtil.addVerificationFailure(t);			
				APP_LOGS.debug("Titles do not match");
				return false;
			}
		return true;
	}
	// compaerStrings
	// compare titles
		public boolean compareNumbers(int expectedVal, int actualValue){
			try{
				Assert.assertEquals(actualValue,expectedVal   );
				}catch(Throwable t){
					ErrorUtil.addVerificationFailure(t);			
					APP_LOGS.debug("Values do not match");
					return false;
				}
			return true;
		}
		
		public boolean checkElementPresence(String xpathKey){
			int count =driver.findElements(By.xpath(OR.getProperty(xpathKey))).size();
			
			try{
			Assert.assertTrue(count>0, "No element present");
			}catch(Throwable t){
				ErrorUtil.addVerificationFailure(t);			
				APP_LOGS.debug("No element present");
				return false;
			}
			return true;
		}
		// your own functions
		// getObjectByID(String id)
		
		public WebElement getObject(String xpathKey){
			
			try{
			WebElement x = driver.findElement(By.xpath(OR.getProperty(xpathKey)));
			return x;
			}catch(Throwable t){
				// report error
				ErrorUtil.addVerificationFailure(t);			
				APP_LOGS.debug("Cannot find object with key -- " +xpathKey);
				return null;
			}
			
		}
		
		
		public String Program(Xls_Reader a, int i)
		{
			
			return a.getCellData("Programs Layout", 0, i);
			
		}
		
		public String SchoolDBN(Xls_Reader a, int j)
		{
			
			return a.getCellData("Programs Layout", 3, j);
			
		}
		public void capturescreenshot(String filename) throws IOException{
			File scrFile = ((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE);
		    FileUtils.copyFile(scrFile, new File(System.getProperty("user.dir")+"\\screenshots\\"+filename+".jpg"));
		    

		}
			
		public String MainWindow()
		{
			
			Set<String> s = driver.getWindowHandles();
			Iterator<String> it = s.iterator();	
		
		String Main = it.next(); //k = 0
		
		
			return Main;
		
		}
		
		public String SubWindow()
		{
			
			Set<String> s = driver.getWindowHandles();
			Iterator<String> it = s.iterator();	
		     it.next();
		String Sub = it.next(); //k = 0
	
			return Sub;
		
		}
		
		public String ProgramPCL()
		{
			String a = "https://s8.semsnycdoe.com/sems/kEnrollmentProcessPcl.do?pcd=" ;
		    String b = "&grd=-2";
		    return (a+program_name()+b);
		}
	
		public void ConfigureSchoolUser()
		{
			String School_DBN=SchoolDBN(programupload,4);
			driver.findElement(By.name("enrollmentProcess")).sendKeys(CONFIG.getProperty("Current_EP"));
			driver.findElement(By.name("schoolDbnOrName")).sendKeys(School_DBN);
			driver.findElement(By.name("schoolDbnOrName")).sendKeys(Keys.ENTER);
			driver.findElement(By.xpath("//*[@id='school']")).click();
			driver.findElement(By.xpath("//*[@alt='Save']")).click();
			
		}
	
	
	public void Alerts()
	{
		Alert alert_name = driver.switchTo().alert();
		alert_name.accept();
	}
	
	public String program_name(){
		
		return Program(programupload,4);
		
	}

	public void NewStd()
	{
		getObject("OSIS").sendKeys("99999999999");
		getObject("OSIS").sendKeys(Keys.ENTER);
		getObject("NewSubmit").click();
			
	}
	
	public void Sib_Mul_Search()
	{
		getObject("OSIS").sendKeys("8888");
		getObject("StdFirstName").sendKeys("aa");
		getObject("StdLastName").sendKeys("a");
		getObject("StdLastName").sendKeys(Keys.ENTER); 
	}
	
	
    public String WLPCL(){
    	String link = "https://s8.semsnycdoe.com/sems/waitlistInfo.action?pcd=TESTDEMOA&grd=-2&pclfid=&tab=&snapShot=false" ;
		return link ;
    }
    
    public void studentCount(List<WebElement> PrintDropdown, int std) throws InterruptedException
	 {
		 for(int i=0;i<=std;i++)
		 {
		 String print1= "//*[@id='dataList";
		 String print2= ".dataFields9.data1']";
		 driver.findElement(By.xpath(print1+i+print2)).click();
		 }
		
		 for (int j=1; j<PrintDropdown.size();j++)
			{	
			 PrintDropdown.get(j).click();
			 Actions action = new Actions(driver);
			 WebElement printclick = driver.findElement(By.xpath("//*[@id='headerTable']/tbody/tr/td/table/tbody/tr[2]/td/table/tbody/tr[2]/td/table/tbody/tr[2]/td/table/tbody/tr/td[1]/table/tbody/tr/td[2]/a"));	
			Thread.sleep(10000);
			action.moveToElement(printclick).click().perform();
			
		 if (j==2 || j==4)
			{
			 WebDriverWait wait = new WebDriverWait(driver, 15, 100) ;
			 try
			 {
			 Thread.sleep(10000);
			 Alert alert = driver.switchTo().alert();
			 alert.dismiss();
			 driver.switchTo().defaultContent();
			}
		      catch (Throwable t)
			 {
		    	  System.out.println("PDF pop up not displayed");
			 }
			}
			}
		
	 }		
    
    public String DataentryURL(){
    	String Std = driver.findElement(By.xpath("//*[@id='rightTableId']/tbody/tr[1]/td[4]")).getText();
    	String URL1 = "https://s8.semsnycdoe.com/sems/viewKStudentApp.do?osisId=";
        String URL2 = "&programCode=TESTDEMOA&grade=-2" ;
    	
    	return (URL1+Std+URL2);
    }
	}

TestsListenerAdapter:
package com.qtpselenium.listener;
import java.util.List;

import org.testng.IInvokedMethod;
import org.testng.IInvokedMethodListener;
import org.testng.ITestResult;
import org.testng.Reporter;
import org.testng.internal.Utils;

import com.qtpselenium.util.ErrorUtil;




public class TestsListenerAdapter implements IInvokedMethodListener {
	
	public void afterInvocation(IInvokedMethod method, ITestResult result) {
		Reporter.setCurrentTestResult(result);

		if (method.isTestMethod()) {
			List<Throwable> verificationFailures = ErrorUtil.getVerificationFailures();
			//if there are verification failures...
			if (verificationFailures.size() != 0) {
				//set the test to failed
				result.setStatus(ITestResult.FAILURE);
				
				//if there is an assertion failure add it to verificationFailures
				if (result.getThrowable() != null) {
					verificationFailures.add(result.getThrowable());
				}
 
				int size = verificationFailures.size();
				//if there's only one failure just set that
				if (size == 1) {
					result.setThrowable(verificationFailures.get(0));
				} else {
					//create a failure message with all failures and stack traces (except last failure)
					StringBuffer failureMessage = new StringBuffer("Multiple failures (").append(size).append("):nn");
					for (int i = 0; i < size-1; i++) {
						failureMessage.append("Failure ").append(i+1).append(" of ").append(size).append(":n");
						Throwable t = verificationFailures.get(i);
						String fullStackTrace = Utils.stackTrace(t, false)[1];
						failureMessage.append(fullStackTrace).append("nn");
					}
 
					//final failure
					Throwable last = verificationFailures.get(size-1);
					failureMessage.append("Failure ").append(size).append(" of ").append(size).append(":n");
					failureMessage.append(last.toString());
 
					//set merged throwable
					Throwable merged = new Throwable(failureMessage.toString());
					merged.setStackTrace(last.getStackTrace());
 
					result.setThrowable(merged);
					
				}
			}
		
		}
		
	}
 
	public void beforeInvocation(IInvokedMethod arg0, ITestResult arg1) {}
 
}

TestCase1:

package com.qtpselenium.suite.Data_Entry_Test_Cases;

import java.util.List;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.SkipException;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

import com.qtpselenium.util.TestUtil;


public class DataEntryCase1 extends TestSuiteBase{
	static boolean fail=false;
	static boolean isTestPass=true;
	static int count =-1;
	
	
	@Test
	public void CreatingNew_Std() {
		
		
		Login(CONFIG.getProperty("schoolUsername") , CONFIG.getProperty("schoolPassword")) ;
		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
		driver.get(ProgramPCL());
	    getObject("addStd_PCL").click();
	    driver.switchTo().window(SubWindow());
	    NewStd();
	    driver.switchTo().window(MainWindow());
	    
	    //Creation of Students:
	    for (int j = 2 ; j<=dataentrystudents.getRowCount("data"); j++)
		{
		for (int i = 0; i<dataentrystudents.getColumnCount("Data"); i++)
		{
		                                
		driver.findElement(By.xpath(dataentrystudents.getCellData("Data",i, 1))).sendKeys(dataentrystudents.getCellData("Data", i, j));
		}
		getObject("DE_Submit").click();
		
		driver.get(ProgramPCL());
	    getObject("addStd_PCL").click();
	    driver.switchTo().window(SubWindow());
	    NewStd();
	    
	    driver.switchTo().window(MainWindow());
	
		}
	
	}	
	@AfterMethod
	public void reportDataSetResult(){
		if(fail){
			isTestPass=false;
			TestUtil.reportDataSetResult(Data_Entry_Test_Cases, this.getClass().getSimpleName(), count+2, "FAIL");
		}
		else
			TestUtil.reportDataSetResult(Data_Entry_Test_Cases, this.getClass().getSimpleName(), count+2, "PASS");

		fail=false;
	}

	@AfterTest
	public void reportTestResult(){
		if(isTestPass)
			TestUtil.reportDataSetResult(Data_Entry_Test_Cases, "Test Cases", TestUtil.getRowNum(Data_Entry_Test_Cases,this.getClass().getSimpleName()), "PASS");
		else
			TestUtil.reportDataSetResult(Data_Entry_Test_Cases, "Test Cases", TestUtil.getRowNum(Data_Entry_Test_Cases,this.getClass().getSimpleName()), "FAIL");
	
	}
	}

Test Case2:

package com.qtpselenium.suite.PreRequisites;

import java.util.List;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.Select;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.Assert;
import org.testng.SkipException;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

import com.qtpselenium.suite.Data_Entry_Test_Cases.TestSuiteBase;
import com.qtpselenium.util.TestUtil;

public class PreReqA_Current_Round extends TestSuiteBase {
	static boolean fail=false;
	static boolean isTestPass=true;
	static int count=-1;
	
		@Test
		public void Roundcheck()
		{
			//Login
			openBrowser();
			Login(CONFIG.getProperty("adminUsername") , CONFIG.getProperty("adminPassword")) ;
			driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
		
		driver.findElement(By.linkText("Enrollment Process Management")).click();
		getObject("ep_Management").sendKeys(CONFIG.getProperty("Current_EP"));
		
		//Verification of Current Round as Round 2
		WebDriverWait Wait = new WebDriverWait (driver,10);
		List<WebElement> Headers = driver.findElements(By.className("normalTabStyle"));
		Headers.get(2).click();
	
		String CurrentRound = new Select (getObject("current_Round")).getFirstSelectedOption().getText();
		
		if(! CurrentRound.equals("Round 2"))
		{
			System.out.println("PreK R1 Round 1 is selected, please update to Round 2");
		}
		
		else
		{
			System.out.println("PreK R1 Round 2 is selected");
		}
		
		 }

		@AfterMethod
		public void reportDataSetResult(){
			if(fail){
				isTestPass=false;
				TestUtil.reportDataSetResult(PreRequisites, this.getClass().getSimpleName(), count+2, "FAIL");
			}
			else
				TestUtil.reportDataSetResult(PreRequisites, this.getClass().getSimpleName(), count+2, "PASS");
	
			fail=false;
		}
			
		@AfterTest
		public void reportTestResult(){
			if(isTestPass)
				TestUtil.reportDataSetResult(PreRequisites, "Test Cases", TestUtil.getRowNum(Data_Entry_Test_Cases,this.getClass().getSimpleName()), "PASS");
			else
				TestUtil.reportDataSetResult(PreRequisites, "Test Cases", TestUtil.getRowNum(Data_Entry_Test_Cases,this.getClass().getSimpleName()), "FAIL");
		
		}	
}

UploadTestcase:

package com.qtpselenium.suite.PreRequisites;

import java.util.List;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.SkipException;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

import com.qtpselenium.suite.Data_Entry_Test_Cases.TestSuiteBase;
import com.qtpselenium.util.TestUtil;

public class PreReqB_ProgramUpload extends TestSuiteBase{
	static boolean fail=false;
	static boolean isTestPass=true;
	static int count = -1;
		
	@Test
	public void ProgramUpload() {
	
		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
		
		List<WebElement> Headers = driver.findElements(By.className("normalTabStyle"));	
		Headers.get(2).click();
		getObject("program_Upload").sendKeys(CONFIG.getProperty("programUploadPath"));
		getObject("program_Upload_Submit").click();
		
		WebDriverWait Wait = new WebDriverWait (driver,60);
		Wait.until(ExpectedConditions.visibilityOfElementLocated(By.className("text_01")));
		System.out.println("Program Uploaded Successfully");
	
		
	}
	
	@AfterMethod
	public void reportDataSetResult(){
		if(fail){
			isTestPass=false;
			TestUtil.reportDataSetResult(PreRequisites, this.getClass().getSimpleName(), count+2, "FAIL");
		}
		else
			TestUtil.reportDataSetResult(PreRequisites, this.getClass().getSimpleName(), count+2, "PASS");

		fail=false;
	}
	
	@AfterTest
	public void reportTestResult(){
		if(isTestPass)
			TestUtil.reportDataSetResult(PreRequisites, "Test Cases", TestUtil.getRowNum(PreRequisites,this.getClass().getSimpleName()), "PASS");
		else
			TestUtil.reportDataSetResult(PreRequisites, "Test Cases", TestUtil.getRowNum(PreRequisites,this.getClass().getSimpleName()), "FAIL");
	
	}
}

TestNG:

<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >

<suite name="My suite">
<listeners>
    <listener class-name="com.qtpselenium.listener.TestsListenerAdapter" />
</listeners>
  <suite-files>
  
   <suite-file path="./PreRequisites.xml" />
   <suite-file path="./Data_Entry_Test_Cases.xml" />
   
  </suite-files>
</suite>

Prerequisite XML:
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="PreRequisites">




<test name="PreReqA_Current_Round">
    <classes>
        <class name="com.qtpselenium.suite.PreRequisites.PreReqA_Current_Round" ></class>  
    </classes>
</test>

<test name="PreReqB_ProgramUpload">
    <classes>
        <class name="com.qtpselenium.suite.PreRequisites.PreReqB_ProgramUpload" ></class>  
    </classes>
</test>

<test name="PreReqC_Permissions">
    <classes>
        <class name="com.qtpselenium.suite.PreRequisites.PreReqC_Permissions" ></class>  
    </classes>
</test>

<test name="PreReqD_ConfigureSchooluser">
    <classes>
        <class name="com.qtpselenium.suite.PreRequisites.PreReqD_ConfigureSchooluser" ></class>  
    </classes>
</test>

<test name="PreReqE_PCLConfig_WLConfig">
    <classes>
        <class name="com.qtpselenium.suite.PreRequisites.PreReqE_PCLConfig_WLConfig" ></class>  
    </classes>
</test>

</suite>

Layout:

src:
com.selenium.base: TestBase

com.selenium.config:
config.PROPERTIES
OR.PROPERTIES

com.selenium.listener:
TestsListenerAdaptor

com.selenium.TestCases:
TestCase1
TestCase2

com.selenium.util:
XLs_Reader.java

com.selenium.xls:
All Excel files

testNG.xml
Prerequisites.xml
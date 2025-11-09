# OOPS-1-EXP-
import java.util.Scanner;
public class Question_1 
{
	public static void main(String args[])
	{
		Scanner sc=new Scanner(System.in);
		System.out.print("Ente your age: ");
		int age=sc.nextInt();
		System.out.print("Ente the day number of your booking \nMon=1\tTue=2\tWed=3\tThu=4\tFri=5\tSat=6\tSun=7 : ");
		int daynum=sc.nextInt();
		double price=200.0;
		if(age<5)
		{
			System.out.println("Free Ticket");
			price=0.00;
		}
		else if(age>5&&age<18)
		{
			System.out.println("40% Discount");
			price=price-(price*0.40);
			
		}
		else if(age>19&&age<60)
		{
			System.out.println("No Discount");
		}
		else if(age>60)
		{
			System.out.println("30% Discount");
			price=price-(price*0.30);
		}
		if(daynum==1||daynum==2||daynum==3||daynum==4||daynum==5)
		{
			System.out.println("You have additional 10% Discount ");
			price=price-(price*0.10);
		}
		System.out.println("Final Ticket Price After Discount: "+ price);
	}

}

 2. import java.util.Scanner;
public class Question_2 
{
	public static void main(String args[])
	{
		Scanner sc=new Scanner(System.in);
		System.out.println("Enter the consumed units for each month");
		double units=0.00;
		for(int i=1;i<=12;i++)
		{
			System.out.print("Ente the price for "+i+" month ");
			units+=sc.nextDouble();
			
		}
		double avg=units/12;
		if(avg>500)
			System.out.println("⚠️High Consumption Alert");
		System.out.println("Your total consumed units is: "+units);
		System.out.println("Your average unit consumption is : " +avg);
	
	}
}

 3.import java.util.Scanner;
public class Question_3 
{
	private static final boolean True = false;

	public static void main(String args[])
	{
		Scanner sc=new Scanner(System.in);
		double balance=10000;
		System.out.println("Welcome to KITS ATNM");
		int choice;
		do
		{
			System.out.println("Choose your option \n1.Check Account Balance\n2.Deposit Money\n3.Withdraw Money\n4.Exit the Application\nType your Option Number:");
			choice=sc.nextInt();
			{
			switch(choice)
			{
			case 1:
			{
				System.out.println("Account Balance= "+balance);
				break;
			}
			case 2:
			{
				System.out.println("Enter the amount to be Deposited");
				double depo=sc.nextDouble();
				balance+=depo;
				System.out.println("Successfull");
				break;
			}
			case 3:
			{
				System.out.println("Ente the amount to be Withdrawdn");
				double withdraw=sc.nextDouble();
				if(withdraw>balance)
					System.out.println("Insufficient Funds in your account");
				else
				{
					balance-=withdraw;
					System.out.println("Successfull");
				}
				break;
			}
			case 4:
			{
				System.out.println("Exiting the Application\nGoodBye");
				break;
			}
			default:
				System.out.println("This choice is not Valid\nChoose a Valid choice");
			}
		}
	}while(choice!=4);
	}

}

4.import java.util.*;
public class Question_4 
{
	public static void main(String args[])
	{
		Scanner sc=new Scanner(System.in);
		Random r=new Random();
		int ran=r.nextInt(101);
		System.out.println("A Random Number is Created You have to Guiess it Good Luck!");
		int chance=1,num;
		do
		{
			System.out.println("Enter Your Guess Number");
			 num=sc.nextInt();
			if(num==ran)
			
				System.out.println("You Got it Right on the "+chance+" chance");
			
			else if(num>ran)
			{
				System.out.println("Your Guess is too High");
				chance++;
			}
			else if(num<ran)
			{
				System.out.println("Your Guess is Too Low");
				chance++;
			}
		}while(num!=ran);
		
	}
}


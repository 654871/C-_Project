--command---
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
Add-Migration InitialCreate
Update-Database
Install-Package Microsoft.EntityFrameworkCore.Design


public interface IEmailSender
  {
      Task SendEmailAsync(string toEmail, string subject, string body);
  }


 public class EmailSender : IEmailSender
 {
     public async Task SendEmailAsync(string toEmail, string subject, string body)
     {
         var smtp = new SmtpClient("smtp.gmail.com", 587)
         {
             Credentials = new NetworkCredential("kuldeepdiwakar9315551035@gmail.com", "lqhr zfxm lupg rdpc"),
             EnableSsl = true
         };

         var message = new MailMessage("kuldeepdiwakar9315551035@gmail.com", toEmail, subject, body);

         await smtp.SendMailAsync(message);
     }
 }



 public static class SessionManager
 {
     private static int? _userId;
     private static string _email;
     private static bool _isAdmin;

     public static void Login(int userId,string email,bool isAdmin)
     {
         _userId = userId;
         _email= email;
         _isAdmin = isAdmin;

     }

     public static void Logout()
     {
         _userId = null;
         _email = null;
         _isAdmin = false;
     }

     public static bool IsLogin()
     {
         return _userId != null;
     }

     public static int GetUserId()
     {
         return (int)_userId;
     }
     public static bool isAdmin()
     {
         return _isAdmin;
     }
 }

//DB Context-------------------------------------------------
  public class AppDbContext : DbContext
   {
       public DbSet<User> Users { get; set; }
       public DbSet<Restaurant> Restaurants { get; set; }
       public DbSet<MenuItem> MenuItems { get; set; }
       public DbSet<Order> Orders { get; set; }
       public DbSet<OrderItem> OrderItems { get; set; }

       protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
       {
           optionsBuilder.UseSqlServer("Server=(localdb)\\MSSQLLocalDB;Database=FoodAppDB;Trusted_Connection=True;TrustServerCertificate=True;");
       }

       protected override void OnModelCreating(ModelBuilder modelBuilder)
       {
           // --- 1. Property Configurations ---
           modelBuilder.Entity<MenuItem>()
               .Property(m => m.Category)
               .HasConversion<string>(); // Stores "Veg", "NonVeg" etc. in DB

           // --- 2. Relationship & Cascade Path Fixes ---

           // Order -> Restaurant (Disable cascade to prevent cycle)
           modelBuilder.Entity<Order>()
               .HasOne(o => o.Restaurant)
               .WithMany(r => r.Orders)
               .HasForeignKey(o => o.RestaurantId)
               .OnDelete(DeleteBehavior.NoAction);

           // Order -> User
           modelBuilder.Entity<Order>()
               .HasOne(o => o.User)
               .WithMany(u => u.Orders)
               .HasForeignKey(o => o.UserId);

           // OrderItem -> Order (Disable cascade)
           modelBuilder.Entity<OrderItem>()
               .HasOne(oi => oi.Order)
               .WithMany(o => o.OrderItems)
               .HasForeignKey(oi => oi.OrderId)
               .OnDelete(DeleteBehavior.NoAction);

           // OrderItem -> MenuItem (Disable cascade)
           modelBuilder.Entity<OrderItem>()
               .HasOne(oi => oi.MenuItem)
               .WithMany(mi => mi.OrderItems)
               .HasForeignKey(oi => oi.MenuItemId)
               .OnDelete(DeleteBehavior.NoAction);

           // MenuItem -> Restaurant
           modelBuilder.Entity<MenuItem>()
               .HasOne(m => m.Restaurant)
               .WithMany(r => r.MenuItems)
               .HasForeignKey(m => m.RestaurantId);

           // --- 3. Pre-seeded Data ---

           // Seed Users
           modelBuilder.Entity<User>().HasData(
               new User { Id = 1, Email = "admin@foodapp.com", Password = "Admin@123", IsAdmin = true },
               new User { Id = 2, Email = "customer@gmail.com", Password = "Kuldeep@123", IsAdmin = false }
           );

           // Seed Restaurants (Must have IDs 1 and 2)
           modelBuilder.Entity<Restaurant>().HasData(
               new Restaurant { Id = 1, Name = "The Grand Bistro", Location = "Downtown", IsActive = true },
               new Restaurant { Id = 2, Name = "Spice Route", Location = "Midtown", IsActive = true }
           );

           // Seed MenuItems (RestaurantId must match the IDs above)
           modelBuilder.Entity<MenuItem>().HasData(
               // Restaurant 1
               new MenuItem { Id = 1, RestaurantId = 1, Name = "Paneer Tikka", Category = Category.Veg, Price = 250.00m, IsAvailable = true },
               new MenuItem { Id = 2, RestaurantId = 1, Name = "Chicken Biryani", Category = Category.NonVeg, Price = 380.00m, IsAvailable = true },
               new MenuItem { Id = 3, RestaurantId = 1, Name = "Cold Coffee", Category = Category.Beverages, Price = 120.00m, IsAvailable = true },
               new MenuItem { Id = 4, RestaurantId = 1, Name = "Chocolate Lava Cake", Category = Category.Desserts, Price = 180.00m, IsAvailable = true },
               new MenuItem { Id = 5, RestaurantId = 1, Name = "Garlic Bread", Category = Category.Veg, Price = 150.00m, IsAvailable = true },

               // Restaurant 2
               new MenuItem { Id = 6, RestaurantId = 2, Name = "Butter Chicken", Category = Category.NonVeg, Price = 420.00m, IsAvailable = true },
               new MenuItem { Id = 7, RestaurantId = 2, Name = "Veg Manchow Soup", Category = Category.Veg, Price = 140.00m, IsAvailable = true },
               new MenuItem { Id = 8, RestaurantId = 2, Name = "Fresh Lime Soda", Category = Category.Beverages, Price = 90.00m, IsAvailable = true },
               new MenuItem { Id = 9, RestaurantId = 2, Name = "Gulab Jamun", Category = Category.Desserts, Price = 110.00m, IsAvailable = true },
               new MenuItem { Id = 10, RestaurantId = 2, Name = "Mutton Seekh Kebab", Category = Category.NonVeg, Price = 450.00m, IsAvailable = true }
           );
       }
   }

//entities-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
public class User
{
    public int Id { get; set; }
    public string Email { get; set; }
    public string Password { get; set; }
    public bool IsAdmin { get; set; }

    // One-to-One: A User can have one Member profile
    public Member Member { get; set; }
}

public class Member
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string PhoneNumber { get; set; }
    public DateTime JoinDate { get; set; }    

    // FK and Navigation for User (One-to-One)
    public int UserId { get; set; }
    public User User { get; set; }

    // FK and Navigation for Plan (Many Members have one Plan)
    public int PlanId { get; set; }
    public Plan Plan { get; set; }

    // One-to-Many: A Member can have multiple Payments
    public List<Payment> Payments { get; set; }
}

public class Plan
{
    public int Id { get; set; }
    public string Name { get; set; } // Changed from PlaneName to string or Enum
    public decimal Price { get; set; }
    public int DurationInDays { get; set; }
    public bool IsActive { get; set; }

    // Navigation: One Plan can be assigned to many Members
    public List<Member> Members { get; set; }
}

public class Payment
{
    public int Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public DateTime PaymentDate { get; set; }
    public string Status { get; set; } // Assuming Status is an Enum or string

    // Foreign Keys and Navigations
    public int MemberId { get; set; }
    public Member Member { get; set; }

    public int PlanId { get; set; }
    public Plan Plan { get; set; }
}


//DTOs---------------------------------------------------------------------------------------------------------------------------------------------------
DTOs/
 ├── Auth/
 ├── Member/
 ├── Plan/
 └── Payment/

 public record LoginDto(
    string Email,
    string Password
);

public record LoginDto(
    string Email,
    string Password
);
public record UserDto(
    int Id,
    string Email,
    bool IsAdmin
);


public record MemberDto(
    int Id,
    string Name,
    string PhoneNumber,
    DateTime JoinDate,
    string PlanName,
    DateTime? StartDate,
    DateTime? EndDate,
    string Status
);

public record PlanDto(
    int Id,
    string Name,
    decimal Price,
    int DurationInDays,
    bool IsActive
);

public record PlanCreateDto(
    string Name,
    decimal Price,
    int DurationInDays
);

public record JoinMembershipDto(
    int PlanId
);

public record RenewMembershipDto(
    int PlanId
);

public record PaymentResponseDto(
    decimal Amount,
    DateTime StartDate,
    DateTime EndDate,
    DateTime PaymentDate,
    Shared.Enum.Status Status
);

public record PaymentDto(
    int MemberId,
    string MemberName,
    string PlanName,
    decimal Amount,
    DateTime StartDate,
    DateTime EndDate,
    string Status
);

repositories----------------------------------------------------------------------------------------------------------------------------------------------------
public interface IUserRepository
{
    Task<User?> GetByEmailAsync(string email);
    Task AddAsync(User user);
}

public interface IMemberRepository
{
    Task<Member?> GetByUserIdAsync(int userId);
    Task<Member?> GetByIdAsync(int id);
    Task<List<Member>> GetAllAsync();
    Task AddAsync(Member member);
    Task UpdateAsync(Member member);
}

public interface IPlanRepository
{
    Task<Plan?> GetByIdAsync(int id);
    Task<List<Plan>> GetAllAsync();
    Task AddAsync(Plan plan);
    Task UpdateAsync(Plan plan);
}

public interface IPaymentRepository
{
    Task AddAsync(Payment payment);
    Task<List<Payment>> GetByMemberIdAsync(int memberId);
    Task<List<Payment>> GetAllAsync();
    Task<Payment?> GetByIdAsync(int id);
    Task UpdateAsync(Payment payment);
}


using DAL.Context;
using DAL.Repositories.Interfaces;
using Microsoft.EntityFrameworkCore;
using Shared.Models;

public class UserRepository : IUserRepository
{
    private readonly AppDbContext _context = new AppDbContext();

    public async Task<User?> GetByEmailAsync(string email)
    {
        return await _context.Users
            .FirstOrDefaultAsync(u => u.Email == email);
    }

    public async Task AddAsync(User user)
    {
        await _context.Users.AddAsync(user);
        await _context.SaveChangesAsync();
    }
}



using DAL.Context;
using DAL.Repositories.Interfaces;
using Microsoft.EntityFrameworkCore;
using Shared.Models;

public class MemberRepository : IMemberRepository
{
    private readonly AppDbContext _context = new AppDbContext();

    public async Task<Member?> GetByUserIdAsync(int userId)
    {
        return await _context.Members
            .FirstOrDefaultAsync(m => m.UserId == userId);
    }

    public async Task<Member?> GetByIdAsync(int id)
    {
        return await _context.Members
            .FirstOrDefaultAsync(m => m.Id == id);
    }

    public async Task<List<Member>> GetAllAsync()
    {
        return await _context.Members.ToListAsync();
    }

    public async Task AddAsync(Member member)
    {
        await _context.Members.AddAsync(member);
        await _context.SaveChangesAsync();
    }

    public async Task UpdateAsync(Member member)
    {
        _context.Members.Update(member);
        await _context.SaveChangesAsync();
    }
}


using DAL.Context;
using DAL.Repositories.Interfaces;
using Microsoft.EntityFrameworkCore;
using Shared.Models;

public class PlanRepository : IPlanRepository
{
    private readonly AppDbContext _context = new AppDbContext();

    public async Task<Plan?> GetByIdAsync(int id)
    {
        return await _context.Plans
            .FirstOrDefaultAsync(p => p.Id == id);
    }

    public async Task<List<Plan>> GetAllAsync()
    {
        return await _context.Plans.ToListAsync();
    }

    public async Task AddAsync(Plan plan)
    {
        await _context.Plans.AddAsync(plan);
        await _context.SaveChangesAsync();
    }

    public async Task UpdateAsync(Plan plan)
    {
        _context.Plans.Update(plan);
        await _context.SaveChangesAsync();
    }
}


using DAL.Context;
using DAL.Repositories.Interfaces;
using Microsoft.EntityFrameworkCore;
using Shared.Models;

public class PaymentRepository : IPaymentRepository
{
    private readonly AppDbContext _context = new AppDbContext();

    public async Task AddAsync(Payment payment)
    {
        await _context.Payments.AddAsync(payment);
        await _context.SaveChangesAsync();
    }

    public async Task<List<Payment>> GetByMemberIdAsync(int memberId)
    {
        return await _context.Payments
            .Where(p => p.MemberId == memberId)
            .ToListAsync();
    }

    public async Task<List<Payment>> GetAllAsync()
    {
        return await _context.Payments.ToListAsync();
    }

    public async Task<Payment?> GetByIdAsync(int id)
    {
        return await _context.Payments
            .FirstOrDefaultAsync(p => p.Id == id);
    }

    public async Task UpdateAsync(Payment payment)
    {
        _context.Payments.Update(payment);
        await _context.SaveChangesAsync();
    }
}
services:-------------------------------------------------------------------------------------------------------------------------------------------------

AuthService   → Login/Register
MemberService → User features
AdminService  → Admin features
PaymentService→ Membership logic
PlanService   → Plan management


public class AuthService : IAuthService
{
    private readonly IUserRepository _userRepo = new UserRepository();
    private readonly IMemberRepository _memberRepo = new MemberRepository();

    public async Task<UserDto?> LoginAsync(LoginDto dto)
    {
        if (string.IsNullOrWhiteSpace(dto.Email) || string.IsNullOrWhiteSpace(dto.Password))
            return null;

        var user = await _userRepo.GetByEmailAsync(dto.Email);
        if (user == null || user.Password != dto.Password)
            return null;

        SessionManager.Login(user.Id, user.Email, user.IsAdmin);

        return new UserDto(user.Id, user.Email, user.IsAdmin);
    }

    public async Task RegisterAsync(RegisterDto dto)
    {
        var existing = await _userRepo.GetByEmailAsync(dto.Email);
        if (existing != null) return;

        var user = new User
        {
            Email = dto.Email,
            Password = dto.Password,
            IsAdmin = false
        };

        await _userRepo.AddAsync(user);

        var member = new Member
        {
            UserId = user.Id,
            Name = dto.Name,
            PhoneNumber = dto.PhoneNumber,
            JoinDate = DateTime.Now
        };

        await _memberRepo.AddAsync(member);
    }
}

public class MemberService : IMemberService
{
    private readonly IMemberRepository _memberRepo = new MemberRepository();
    private readonly IPlanRepository _planRepo = new PlanRepository();
    private readonly IPaymentRepository _paymentRepo = new PaymentRepository();

    public async Task<List<PlanDto>> GetPlansAsync()
    {
        var plans = await _planRepo.GetAllAsync();

        return plans.Where(p => p.IsActive)
            .Select(p => new PlanDto(p.Id, p.Name, p.Price, p.DurationInDays, p.IsActive))
            .ToList();
    }

    public async Task<bool> JoinMembershipAsync(int userId, JoinMembershipDto dto)
    {
        var member = await _memberRepo.GetByUserIdAsync(userId);
        if (member == null) return false;

        var plan = await _planRepo.GetByIdAsync(dto.PlanId);
        if (plan == null || !plan.IsActive) return false;

        var start = DateTime.Now;
        var end = start.AddDays(plan.DurationInDays);

        var payment = new Payment
        {
            MemberId = member.Id,
            PlanId = plan.Id,
            Amount = plan.Price,
            StartDate = start,
            EndDate = end,
            PaymentDate = DateTime.Now,
            Status = Shared.Enum.Status.Active
        };

        await _paymentRepo.AddAsync(payment);

        return true;
    }

    public async Task<bool> RenewMembershipAsync(int userId, RenewMembershipDto dto)
    {
        var member = await _memberRepo.GetByUserIdAsync(userId);
        if (member == null) return false;

        var plan = await _planRepo.GetByIdAsync(dto.PlanId);
        if (plan == null) return false;

        var lastPayment = (await _paymentRepo.GetByMemberIdAsync(member.Id))
            .OrderByDescending(p => p.EndDate)
            .FirstOrDefault();

        DateTime start = DateTime.Now;

        if (lastPayment != null && lastPayment.EndDate > DateTime.Now)
            start = lastPayment.EndDate;

        var end = start.AddDays(plan.DurationInDays);

        var payment = new Payment
        {
            MemberId = member.Id,
            PlanId = plan.Id,
            Amount = plan.Price,
            StartDate = start,
            EndDate = end,
            PaymentDate = DateTime.Now,
            Status = Shared.Enum.Status.Active
        };

        await _paymentRepo.AddAsync(payment);

        return true;
    }

    public async Task<MemberDto?> GetMyMembershipAsync(int userId)
    {
        var member = await _memberRepo.GetByUserIdAsync(userId);
        if (member == null) return null;

        var payments = await _paymentRepo.GetByMemberIdAsync(member.Id);

        var latest = payments.OrderByDescending(p => p.EndDate).FirstOrDefault();
        if (latest == null) return null;

        var plan = await _planRepo.GetByIdAsync(latest.PlanId);

        return new MemberDto(
            member.Id,
            member.Name,
            member.PhoneNumber,
            member.JoinDate,
            plan.Name,
            latest.StartDate,
            latest.EndDate,
            latest.Status.ToString()
        );
    }
}

public class PlanService : IPlanService
{
    private readonly IPlanRepository _planRepo = new PlanRepository();

    public async Task AddAsync(PlanCreateDto dto)
    {
        var plan = new Plan
        {
            Name = dto.Name,
            Price = dto.Price,
            DurationInDays = dto.DurationInDays,
            IsActive = true
        };

        await _planRepo.AddAsync(plan);
    }

    public async Task<List<PlanDto>> GetAllAsync()
    {
        var plans = await _planRepo.GetAllAsync();

        return plans.Select(p => new PlanDto(
            p.Id, p.Name, p.Price, p.DurationInDays, p.IsActive)).ToList();
    }

    public async Task TogglePlanAsync(int id)
    {
        var plan = await _planRepo.GetByIdAsync(id);
        if (plan == null) return;

        plan.IsActive = !plan.IsActive;
        await _planRepo.UpdateAsync(plan);
    }
}

public class PaymentService : IPaymentService
{
    private readonly IPaymentRepository _paymentRepo = new PaymentRepository();

    public async Task<List<PaymentResponseDto>> GetAllAsync()
    {
        var payments = await _paymentRepo.GetAllAsync();

        return payments.Select(p => new PaymentResponseDto(
            p.Amount,
            p.StartDate,
            p.EndDate,
            p.PaymentDate,
            p.Status
        )).ToList();
    }
}

public class AdminService : IAdminService
{
    private readonly IMemberRepository _memberRepo = new MemberRepository();
    private readonly IPaymentRepository _paymentRepo = new PaymentRepository();
    private readonly IPlanRepository _planRepo = new PlanRepository();

    public async Task<List<MemberDto>> GetAllMembersAsync()
    {
        var members = await _memberRepo.GetAllAsync();

        return members.Select(m => new MemberDto(
            m.Id,
            m.Name,
            m.PhoneNumber,
            m.JoinDate,
            "",
            null,
            null,
            ""
        )).ToList();
    }

    public async Task<List<PaymentDto>> GetActiveMembershipsAsync()
    {
        var payments = await _paymentRepo.GetAllAsync();

        return payments
            .Where(p => p.Status == Shared.Enum.Status.Active)
            .Select(p => new PaymentDto(
                p.MemberId,
                "",
                "",
                p.Amount,
                p.StartDate,
                p.EndDate,
                p.Status.ToString()
            )).ToList();
    }

    public async Task AddPlanAsync(PlanCreateDto dto)
    {
        var plan = new Plan
        {
            Name = dto.Name,
            Price = dto.Price,
            DurationInDays = dto.DurationInDays,
            IsActive = true
        };

        await _planRepo.AddAsync(plan);
    }

    public async Task TogglePlanStatusAsync(int planId)
    {
        var plan = await _planRepo.GetByIdAsync(planId);
        if (plan == null) return;

        plan.IsActive = !plan.IsActive;
        await _planRepo.UpdateAsync(plan);
    }
}

-------------------------------------------UI----------------------------------

using BLL.Services.Implementations;
using BLL.Services.Interfaces;
using Shared.DTOs;
using System;
using System.Threading.Tasks;

public class PublicMenu
{
    private static IAuthService _authService = new AuthService();

    public static async Task Show()
    {
        Console.Clear();
        Console.WriteLine("===== PUBLIC MENU =====");
        Console.WriteLine("1. Login");
        Console.WriteLine("2. Register");
        Console.WriteLine("0. Exit");

        Console.Write("Enter choice: ");
        var choice = Console.ReadLine();

        switch (choice)
        {
            case "1":
                await Login();
                break;

            case "2":
                await Register();
                break;

            case "0":
                Environment.Exit(0);
                break;

            default:
                Console.WriteLine("Invalid choice");
                break;
        }

        Console.WriteLine("\nPress any key...");
        Console.ReadKey();
    }

    private static async Task Login()
    {
        Console.Write("Email: ");
        var email = Console.ReadLine();

        Console.Write("Password: ");
        var password = Console.ReadLine();

        var user = await _authService.LoginAsync(new LoginDto(email, password));

        if (user == null)
        {
            Console.WriteLine("Invalid credentials");
            return;
        }

        Console.WriteLine("Login successful!");

        if (user.IsAdmin)
            await AdminMenu.Show();
        else
            await MemberMenu.Show();
    }

    private static async Task Register()
    {
        Console.Write("Email: ");
        var email = Console.ReadLine();

        Console.Write("Password: ");
        var password = Console.ReadLine();

        Console.Write("Name: ");
        var name = Console.ReadLine();

        Console.Write("Phone: ");
        var phone = Console.ReadLine();

        await _authService.RegisterAsync(
            new RegisterDto(email, password, name, phone)
        );

        Console.WriteLine("Registration successful!");
    }
}

-----------cutomer menu-------------



using BLL.Services.Implementations;
using BLL.Services.Interfaces;
using Shared.DTOs;
using System;
using System.Threading.Tasks;

public class MemberMenu
{
    private static IMemberService _memberService = new MemberService();

    public static async Task Show()
    {
        while (true)
        {
            Console.Clear();
            Console.WriteLine("===== MEMBER MENU =====");
            Console.WriteLine("1. View Plans");
            Console.WriteLine("2. Join Membership");
            Console.WriteLine("3. Renew Membership");
            Console.WriteLine("4. View My Membership");
            Console.WriteLine("0. Logout");

            Console.Write("Enter choice: ");
            var choice = Console.ReadLine();

            switch (choice)
            {
                case "1":
                    var plans = await _memberService.GetPlansAsync();
                    foreach (var p in plans)
                        Console.WriteLine($"{p.Id} | {p.Name} | ₹{p.Price}");
                    break;

                case "2":
                    Console.Write("Plan Id: ");
                    int planId = int.Parse(Console.ReadLine());

                    await _memberService.JoinMembershipAsync(
                        SessionManager.UserId,
                        new JoinMembershipDto(planId)
                    );
                    Console.WriteLine("Joined!");
                    break;

                case "3":
                    Console.Write("Plan Id: ");
                    int renewId = int.Parse(Console.ReadLine());

                    await _memberService.RenewMembershipAsync(
                        SessionManager.UserId,
                        new RenewMembershipDto(renewId)
                    );
                    Console.WriteLine("Renewed!");
                    break;

                case "4":
                    var m = await _memberService.GetMyMembershipAsync(SessionManager.UserId);

                    if (m == null)
                        Console.WriteLine("No membership");
                    else
                        Console.WriteLine($"{m.Name} | {m.PlanName} | {m.EndDate}");
                    break;

                case "0":
                    return;
            }

            Console.WriteLine("\nPress any key...");
            Console.ReadKey();
        }
    }
}


-------------------Admin menu-------------------------


using BLL.Services.Implementations;
using BLL.Services.Interfaces;
using Shared.DTOs;
using System;
using System.Threading.Tasks;

public class AdminMenu
{
    private static IAdminService _adminService = new AdminService();

    public static async Task Show()
    {
        while (true)
        {
            Console.Clear();
            Console.WriteLine("===== ADMIN MENU =====");
            Console.WriteLine("1. View All Members");
            Console.WriteLine("2. View Active Memberships");
            Console.WriteLine("3. Add Plan");
            Console.WriteLine("4. Toggle Plan Status");
            Console.WriteLine("0. Logout");

            Console.Write("Enter choice: ");
            var choice = Console.ReadLine();

            switch (choice)
            {
                case "1":
                    var members = await _adminService.GetAllMembersAsync();
                    foreach (var m in members)
                        Console.WriteLine($"{m.Name} | {m.PhoneNumber}");
                    break;

                case "2":
                    var active = await _adminService.GetActiveMembershipsAsync();
                    foreach (var a in active)
                        Console.WriteLine($"{a.MemberId} | {a.PlanName} | {a.EndDate}");
                    break;

                case "3":
                    Console.Write("Name: ");
                    var name = Console.ReadLine();

                    Console.Write("Price: ");
                    decimal price = decimal.Parse(Console.ReadLine());

                    Console.Write("Days: ");
                    int days = int.Parse(Console.ReadLine());

                    await _adminService.AddPlanAsync(
                        new PlanCreateDto(name, price, days)
                    );
                    Console.WriteLine("Plan added!");
                    break;

                case "4":
                    Console.Write("Plan Id: ");
                    int id = int.Parse(Console.ReadLine());

                    await _adminService.TogglePlanStatusAsync(id);
                    Console.WriteLine("Updated!");
                    break;

                case "0":
                    return;
            }

            Console.WriteLine("\nPress any key...");
            Console.ReadKey();
        }
    }
}

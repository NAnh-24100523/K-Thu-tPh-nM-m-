# K-Thu-tPh-nM-m-
Code Ứng Dụng Hệ Thống Quản Lý Thư Viện 
package com.library.config;

import com.library.model.*;
import java.util.*;

public class DatabaseContext {
    private static DatabaseContext instance;
    
    public Map<String, Book> books = new HashMap<>();
    public Map<String, User> users = new HashMap<>();
    public List<BorrowOrder> orders = new ArrayList<>();

    private DatabaseContext() {
        // Chèn dữ liệu mẫu (Seed Data)
        books.put("B001", new Book("B001", "Clean Code", "Robert C. Martin", 3));
        books.put("B002", new Book("B002", "Design Patterns", "Gang of Four", 1));
        
        users.put("U001", new User("U001", "Nguyen Van A", "STUDENT"));
        users.put("U002", new User("U002", "Tran Thi B", "TEACHER"));
    }

    public static synchronized DatabaseContext getInstance() {
        if (instance == null) {
            instance = new DatabaseContext();
        }
        return instance;
    }
}

package com.library.model;
import java.time.LocalDate;

public class Book {
    public String id;
    public String title;
    public String author;
    public int availableQuantity;

    public Book(String id, String title, String author, int qty) {
        this.id = id; this.title = title; this.author = author; this.availableQuantity = qty;
    }
}

public class User {
    public String id;
    public String fullName;
    public String role; // STUDENT hoặc TEACHER

    public User(String id, String fullName, String role) {
        this.id = id; this.fullName = fullName; this.role = role;
    }
}

public class BorrowOrder {
    public String orderId;
    public String userId;
    public String bookId;
    public LocalDate borrowDate;
    public LocalDate dueDate;
    public LocalDate returnDate;
    public boolean isReturned = false;

    public BorrowOrder(String userId, String bookId, int borrowDays) {
        this.orderId = UUID.randomUUID().toString().substring(0, 8);
        this.userId = userId;
        this.bookId = bookId;
        this.borrowDate = LocalDate.now();
        this.dueDate = LocalDate.now().plusDays(borrowDays);
    }
}

package com.library.strategy;

// Interface chung cho chiến lược tính tiền phạt
public interface PenaltyStrategy {
    double calculatePenalty(long daysOverdue);
}

// Phạt cho Sinh viên: 5,000đ / ngày quá hạn
class StudentPenaltyStrategy implements PenaltyStrategy {
    public double calculatePenalty(long daysOverdue) { return daysOverdue * 5000; }
}

// Phạt cho Giảng viên: Ưu đãi chỉ 2,000đ / ngày quá hạn
class TeacherPenaltyStrategy implements PenaltyStrategy {
    public double calculatePenalty(long daysOverdue) { return daysOverdue * 2000; }
}

// Factory đơn giản để chọn Chiến lược dựa trên vai trò của User
public class PenaltyStrategyFactory {
    public static PenaltyStrategy getStrategy(String role) {
        if ("TEACHER".equalsIgnoreCase(role)) return new TeacherPenaltyStrategy();
        return new StudentPenaltyStrategy(); // Mặc định là Student
    }
}
package com.library.service;
import com.library.config.DatabaseContext;
import com.library.model.*;
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

public class LibraryService {
    private DatabaseContext db = DatabaseContext.getInstance();

    public void updateBookStock(String bookId, int amount) {
        Book book = db.books.get(bookId);
        if (book != null) book.availableQuantity += amount;
    }

    public BorrowOrder createOrder(String userId, String bookId, int days) {
        BorrowOrder order = new BorrowOrder(userId, bookId, days);
        db.orders.add(order);
        return order;
    }

    public BorrowOrder findActiveOrder(String userId, String bookId) {
        return db.orders.stream()
                .filter(o -> o.userId.equals(userId) && o.bookId.equals(bookId) && !o.isReturned)
                .findFirst().orElse(null);
    }
}

package com.library.facade;

import com.library.config.DatabaseContext;
import com.library.model.*;
import com.library.service.LibraryService;
import com.library.strategy.*;
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

public class LibraryFacade {
    private DatabaseContext db = DatabaseContext.getInstance();
    private LibraryService libraryService = new LibraryService();

    // Hệ thống tự động xử lý kiểm tra kho, tạo phiếu, trừ số lượng
    public boolean borrowBook(String userId, String bookId, int days) {
        User user = db.users.get(userId);
        Book book = db.books.get(bookId);

        if (user == null || book == null || book.availableQuantity <= 0) {
            System.out.println("❌ Mượn sách thất bại: Sách đã hết hoặc thông tin không hợp lệ.");
            return false;
        }

        libraryService.createOrder(userId, bookId, days);
        libraryService.updateBookStock(bookId, -1);
        System.out.println("✅ " + user.fullName + " mượn thành công cuốn '" + book.title + "'. Hạn trả: " + LocalDate.now().plusDays(days));
        return true;
    }

    // Hệ thống tự động tính ngày quá hạn, áp dụng Strategy để tính tiền phạt, hoàn kho
    public void returnBook(String userId, String bookId, LocalDate actualReturnDate) {
        BorrowOrder order = libraryService.findActiveOrder(userId, bookId);
        if (order == null) {
            System.out.println("❌ Không tìm thấy phiếu mượn hợp lệ.");
            return;
        }

        order.returnDate = actualReturnDate;
        order.isReturned = true;
        libraryService.updateBookStock(bookId, 1);

        System.out.print("🔄 Trả sách thành công! ");
        // Kiểm tra quá hạn và tính phạt
        if (actualReturnDate.isAfter(order.dueDate)) {
            long daysOverdue = ChronoUnit.DAYS.between(order.dueDate, actualReturnDate);
            User user = db.users.get(userId);
            PenaltyStrategy strategy = PenaltyStrategyFactory.getStrategy(user.role);
            double fine = strategy.calculatePenalty(daysOverdue);
            System.out.println("⚠️ Quá hạn " + daysOverdue + " ngày. Số tiền phạt: " + String.format("%,.0f", fine) + " VNĐ.");
        } else {
            System.out.println("🎉 Đúng hạn. Không bị phạt.");
        }
    }
}

package com.library;

import com.library.facade.LibraryFacade;
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LibraryFacade library = new LibraryFacade();

        System.out.println("--- KỊCH BẢN 1: SINH VIÊN MƯỢN SÁCH VÀ TRẢ QUÁ HẠN ---");
        // Sinh viên U001 mượn sách B002 trong vòng 7 ngày
        library.borrowBook("U001", "B002", 7);
        // Giả lập tình huống: 10 ngày sau mới đem trả (Quá hạn 3 ngày)
        LocalDate tenDaysLater = LocalDate.now().plusDays(10);
        library.returnBook("U001", "B002", tenDaysLater);

        System.out.println("\n--- KỊCH BẢN 2: GIẢNG VIÊN MƯỢN SÁCH VÀ TRẢ QUÁ HẠN ---");
        // Giảng viên U002 mượn cuốn sách B002 đó (vì đã được hoàn kho)
        library.borrowBook("U002", "B002", 7);
        // Giảng viên cũng trả muộn 3 ngày, nhưng phí phạt của giảng viên sẽ rẻ hơn
        library.returnBook("U002", "B002", tenDaysLater);
    }
}
# update

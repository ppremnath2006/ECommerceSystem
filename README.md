import java.util.*;

// ------------------------ Product Class ------------------------
class Product {
    private int productId;
    private String name;
    private double price;
    private int stock;

    public Product(int productId, String name, double price, int stock) {
        this.productId = productId;
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public boolean isInStock(int quantity) {
        return stock >= quantity;
    }

    public void updateStock(int quantity) {
        stock += quantity; // Can be negative to reduce stock
    }

    public void displayProduct() {
        System.out.println("ID: " + productId + ", Name: " + name + ", Price: " + price + ", Stock: " + stock);
    }

    public int getProductId() { return productId; }
    public double getPrice() { return price; }
}

// ------------------------ Customer Class ------------------------
class Customer {
    private int customerId;
    private String name;
    private String email;

    public Customer(int customerId, String name, String email) {
        this.customerId = customerId;
        this.name = name;
        this.email = email;
    }

    public void displayCustomer() {
        System.out.println("ID: " + customerId + ", Name: " + name + ", Email: " + email);
    }

    public int getCustomerId() { return customerId; }
}

// ------------------------ OrderItem Class ------------------------
class OrderItem {
    private Product product;
    private int quantity;
    private double price;

    public OrderItem(Product product, int quantity) {
        this.product = product;
        this.quantity = quantity;
        this.price = product.getPrice() * quantity;
    }

    public double calculatePrice() {
        return price;
    }

    public Product getProduct() { return product; }
    public int getQuantity() { return quantity; }
}

// ------------------------ Order Class ------------------------
class Order {
    private int orderId;
    private Customer customer;
    private List<OrderItem> items;
    private String status;

    public Order(int orderId, Customer customer) {
        this.orderId = orderId;
        this.customer = customer;
        items = new ArrayList<>();
        status = "Pending";
    }

    public void addItem(OrderItem item) {
        items.add(item);
    }

    public double calculateTotal() {
        double total = 0;
        for (OrderItem item : items)
            total += item.calculatePrice();
        return total;
    }

    public void displayOrder() {
        System.out.println("\nOrder ID: " + orderId + ", Customer: " + customer.getCustomerId() + ", Status: " + status);
        for (OrderItem item : items) {
            System.out.println("Product: " + item.getProduct().getProductId() + ", Qty: " + item.getQuantity() + ", Price: " + item.calculatePrice());
        }
        System.out.println("Total Amount: " + calculateTotal());
    }

    public List<OrderItem> getItems() { return items; }
    public void setStatus(String status) { this.status = status; }
    public String getStatus() { return status; }
}

// ------------------------ Payment Class ------------------------
class Payment {
    private int paymentId;
    private Order order;
    private double amount;
    private String status;

    public Payment(int paymentId, Order order) {
        this.paymentId = paymentId;
        this.order = order;
        this.amount = order.calculateTotal();
        this.status = "Pending";
    }

    public boolean processPayment() {
        // Simulate successful payment
        status = "Successful";
        order.setStatus("Paid");
        System.out.println("Payment of " + amount + " processed successfully.");
        return true;
    }

    public String getStatus() { return status; }
}

// ------------------------ Shipment Class ------------------------
class Shipment {
    private int shipmentId;
    private Order order;
    private String status;

    public Shipment(int shipmentId, Order order) {
        this.shipmentId = shipmentId;
        this.order = order;
        status = "Pending";
    }

    public void shipOrder() {
        if (order.getStatus().equals("Paid")) {
            status = "Shipped";
            order.setStatus("Shipped");
            System.out.println("Order shipped successfully.");
        } else {
            System.out.println("Payment not completed. Cannot ship order.");
        }
    }
}

// ------------------------ ReturnRequest Class ------------------------
class ReturnRequest {
    private int returnId;
    private OrderItem orderItem;
    private int quantity;
    private String status;

    public ReturnRequest(int returnId, OrderItem orderItem, int quantity) {
        this.returnId = returnId;
        this.orderItem = orderItem;
        this.quantity = quantity;
        this.status = "Pending";
    }

    public void processReturn() {
        if (quantity <= orderItem.getQuantity()) {
            orderItem.getProduct().updateStock(quantity);
            status = "Approved";
            System.out.println("Return approved for " + quantity + " items.");
        } else {
            status = "Rejected";
            System.out.println("Return rejected: quantity exceeds purchased.");
        }
    }
}

// ------------------------ Main Class ------------------------
public class ECommerceApp {
    static Scanner sc = new Scanner(System.in);
    static List<Product> products = new ArrayList<>();
    static List<Customer> customers = new ArrayList<>();
    static List<Order> orders = new ArrayList<>();
    static int orderCounter = 1, paymentCounter = 1, shipmentCounter = 1, returnCounter = 1;

    public static void main(String[] args) {
        while (true) {
            System.out.println("\nE-Commerce Menu:");
            System.out.println("1. Add Product");
            System.out.println("2. Add Customer");
            System.out.println("3. Place Order");
            System.out.println("4. Make Payment");
            System.out.println("5. Ship Order");
            System.out.println("6. Request Return");
            System.out.println("7. Display Products");
            System.out.println("8. Exit");
            System.out.print("Enter choice: ");
            int choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1 -> addProduct();
                case 2 -> addCustomer();
                case 3 -> placeOrder();
                case 4 -> makePayment();
                case 5 -> shipOrder();
                case 6 -> requestReturn();
                case 7 -> displayProducts();
                case 8 -> System.exit(0);
                default -> System.out.println("Invalid option!");
            }
        }
    }

    static void addProduct() {
        System.out.print("Enter Product ID, Name, Price, Stock: ");
        int id = sc.nextInt();
        String name = sc.next();
        double price = sc.nextDouble();
        int stock = sc.nextInt();
        products.add(new Product(id, name, price, stock));
        System.out.println("Product added successfully.");
    }

    static void addCustomer() {
        System.out.print("Enter Customer ID, Name, Email: ");
        int id = sc.nextInt();
        String name = sc.next();
        String email = sc.next();
        customers.add(new Customer(id, name, email));
        System.out.println("Customer added successfully.");
    }

    static void placeOrder() {
        System.out.print("Enter Customer ID: ");
        int custId = sc.nextInt();
        Customer customer = customers.stream().filter(c -> c.getCustomerId() == custId).findFirst().orElse(null);
        if (customer == null) { System.out.println("Customer not found."); return; }

        Order order = new Order(orderCounter++, customer);

        while (true) {
            System.out.print("Enter Product ID to add (0 to finish): ");
            int pid = sc.nextInt();
            if (pid == 0) break;
            Product product = products.stream().filter(p -> p.getProductId() == pid).findFirst().orElse(null);
            if (product == null) { System.out.println("Product not found."); continue; }
            System.out.print("Enter Quantity: ");
            int qty = sc.nextInt();
            if (!product.isInStock(qty)) { System.out.println("Insufficient stock."); continue; }
            product.updateStock(-qty);
            order.addItem(new OrderItem(product, qty));
        }

        orders.add(order);
        order.displayOrder();
    }

    static void makePayment() {
        System.out.print("Enter Order ID: ");
        int oid = sc.nextInt();
        if (oid <= 0 || oid > orders.size()) { System.out.println("Invalid Order ID."); return; }
        Order order = orders.get(oid - 1);
        if (!order.getStatus().equals("Pending")) { System.out.println("Payment already made or shipped."); return; }

        Payment payment = new Payment(paymentCounter++, order);
        payment.processPayment();
    }

    static void shipOrder() {
        System.out.print("Enter Order ID: ");
        int oid = sc.nextInt();
        if (oid <= 0 || oid > orders.size()) { System.out.println("Invalid Order ID."); return; }
        Order order = orders.get(oid - 1);
        Shipment shipment = new Shipment(shipmentCounter++, order);
        shipment.shipOrder();
    }

    static void requestReturn() {
        System.out.print("Enter Order ID: ");
        int oid = sc.nextInt();
        if (oid <= 0 || oid > orders.size()) { System.out.println("Invalid Order ID."); return; }
        Order order = orders.get(oid - 1);
        System.out.print("Enter Product ID to return: ");
        int pid = sc.nextInt();
        OrderItem item = order.getItems().stream().filter(i -> i.getProduct().getProductId() == pid).findFirst().orElse(null);
        if (item == null) { System.out.println("Product not found in order."); return; }
        System.out.print("Enter quantity to return: ");
        int qty = sc.nextInt();
        ReturnRequest request = new ReturnRequest(returnCounter++, item, qty);
        request.processReturn();
    }

    static void displayProducts() {
        System.out.println("\nAvailable Products:");
        for (Product p : products) p.displayProduct();
    }
}

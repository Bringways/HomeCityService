import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.Executors;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class HyderabadCleaningServiceServer {

    private static final int PORT = 8080;
    private static final String CITY = "Hyderabad";
    private static final String CURRENCY = "INR";

    private final Map<String, ServicePackage> catalog = new ConcurrentHashMap<>();
    private final Map<String, BookingRecord> bookings = new ConcurrentHashMap<>();

    public static void main(String[] args) throws IOException {
        HyderabadCleaningServiceServer app = new HyderabadCleaningServiceServer();
        app.seedCatalog();
        app.start();
    }

    private void seedCatalog() {
        List<String> industryStandards = List.of(
            "IS / EPA-registered neutral pH surface disinfectants and approved consumables",
            "Color-coded microfiber cloths and single-use hygiene supplies to prevent cross-contamination",
            "HEPA-filtered commercial vacuums and calibrated service equipment",
            "Low-VOC, non-corrosive, and food/skin-safe solutions per service protocol"
        );

        ServicePackage apartment = new ServicePackage(
            "APT-4000",
            "Apartment Cleaning",
            4000,
            "Deep and routine cleaning for 1BHK, 2BHK, and 3BHK apartments across Hyderabad.",
            List.of(
                "Neutral pH floor & tile cleaner",
                "Food-safe kitchen degreaser & sanitizer",
                "Bathroom descaler & disinfectant",
                "HEPA vacuum & microfiber dusting"
            ),
            industryStandards
        );

        ServicePackage villa = new ServicePackage(
            "VIL-6500",
            "Villa Cleaning",
            6500,
            "Multi-level deep cleaning for independent houses and duplex/triplex villas, including patios and staircases.",
            List.of(
                "Stone-safe neutral cleaner (marble, granite, vitrified tiles)",
                "Heavy-duty grease & appliance degreaser",
                "Hospital-grade bathroom & fixture sanitizer",
                "Exterior/balcony surface wash & HEPA vacuum"
            ),
            industryStandards
        );

        ServicePackage commercial = new ServicePackage(
            "COM-8500",
            "Commercial Cleaning",
            8500,
            "Scheduled and deep sanitation for offices, clinics, retail stores, and commercial workspaces.",
            List.of(
                "EPA/IS-listed broad-spectrum surface disinfectant",
                "Anti-static glass & workstation cleaner",
                "High-traffic floor scrub & neutral finish",
                "HEPA filtration & color-coded washroom sanitation"
            ),
            industryStandards
        );

        ServicePackage maleSalon = new ServicePackage(
            "SAL-M-399",
            "Male Salon",
            399,
            "At-home grooming and men's salon services across Hyderabad using sanitized tools.",
            List.of(
                "Hospital-grade clipper/razor blade sanitizer",
                "Dermatologically tested grooming & beard care products",
                "Single-use neck strips, capes, and sterile towels"
            ),
            industryStandards
        );

        ServicePackage femaleSalon = new ServicePackage(
            "SAL-F-399",
            "Female Salon",
            399,
            "At-home women's salon and beauty care services across Hyderabad with hygiene-sealed kits.",
            List.of(
                "Single-use waxing spatulas, strips, and disposable hygiene sheets",
                "Skin-tested cleansers, toners, and salon formulations",
                "UV/chemical-sanitized combs, brushes, and tools"
            ),
            industryStandards
        );

        ServicePackage pestControl = new ServicePackage(
            "PST-699",
            "Pest Control",
            699,
            "Targeted home pest treatment for cockroaches, ants, and common household pests.",
            List.of(
                "CIB&RC / EPA-registered gel baits and low-odor residual sprays",
                "Crack-and-crevice precision applicator tips",
                "Safe-entry ventilation & surface protection protocol"
            ),
            industryStandards
        );

        ServicePackage acService = new ServicePackage(
            "ACS-699",
            "AC Service",
            699,
            "Split and window AC servicing including filter wash, coil cleaning, and airflow inspection.",
            List.of(
                "Non-corrosive evaporator & condenser coil cleaner",
                "Antibacterial filter wash & drain-line flush",
                "Protective service jacket to catch wash water"
            ),
            industryStandards
        );

        ServicePackage fridgeCleaning = new ServicePackage(
            "FRG-699",
            "Fridge Cleaning",
            699,
            "Deep interior and exterior cleaning and odor-neutralizing sanitation for refrigerators.",
            List.of(
                "Food-safe, non-toxic interior sanitizer & deodorizer",
                "Gasket & drip-tray degreaser",
                "Microfiber wipe-down safe for food-contact surfaces"
            ),
            industryStandards
        );

        List<ServicePackage> allServices = List.of(
            apartment,
            villa,
            commercial,
            maleSalon,
            femaleSalon,
            pestControl,
            acService,
            fridgeCleaning
        );

        for (ServicePackage pkg : allServices) {
            catalog.put(pkg.id(), pkg);
        }
    }

    private int getLowestStartingPrice() {
        return catalog.values().stream()
            .mapToInt(ServicePackage::startingPriceInr)
            .min()
            .orElse(399);
    }

    private void start() throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(PORT), 0);

        server.createContext("/api/services", this::handleServices);
        server.createContext("/api/bookings", this::handleBookings);

        server.setExecutor(Executors.newCachedThreadPool());
        server.start();

        System.out.println("Cleaning & home service API running on http://localhost:" + PORT);
        System.out.println("Lowest starting price: " + getLowestStartingPrice() + " " + CURRENCY + " in " + CITY);
        System.out.println("Try: GET http://localhost:" + PORT + "/api/services");
    }

    private void handleServices(HttpExchange exchange) throws IOException {
        addCorsHeaders(exchange);

        if ("OPTIONS".equalsIgnoreCase(exchange.getRequestMethod())) {
            exchange.sendResponseHeaders(204, -1);
            return;
        }

        if (!"GET".equalsIgnoreCase(exchange.getRequestMethod())) {
            sendJson(exchange, 405, "{\"error\":\"Method not allowed\"}");
            return;
        }

        StringBuilder json = new StringBuilder();
        json.append("{");
        json.append("\"city\":\"").append(escapeJson(CITY)).append("\",");
        json.append("\"currency\":\"").append(CURRENCY).append("\",");
        json.append("\"startingPrice\":").append(getLowestStartingPrice()).append(",");
        json.append("\"services\":[");

        List<String> displayOrder = List.of(
            "APT-4000",
            "VIL-6500",
            "COM-8500",
            "SAL-M-399",
            "SAL-F-399",
            "PST-699",
            "ACS-699",
            "FRG-699"
        );

        for (int i = 0; i < displayOrder.size(); i++) {
            if (i > 0) json.append(",");
            json.append(catalog.get(displayOrder.get(i)).toJson());
        }

        json.append("]}");
        sendJson(exchange, 200, json.toString());
    }

    private void handleBookings(HttpExchange exchange) throws IOException {
        addCorsHeaders(exchange);

        if ("OPTIONS".equalsIgnoreCase(exchange.getRequestMethod())) {
            exchange.sendResponseHeaders(204, -1);
            return;
        }

        if ("GET".equalsIgnoreCase(exchange.getRequestMethod())) {
            StringBuilder json = new StringBuilder("{\"bookings\":[");
            boolean first = true;
            for (BookingRecord record : bookings.values()) {
                if (!first) json.append(",");
                json.append(record.toJson());
                first = false;
            }
            json.append("]}");
            sendJson(exchange, 200, json.toString());
            return;
        }

        if (!"POST".equalsIgnoreCase(exchange.getRequestMethod())) {
            sendJson(exchange, 405, "{\"error\":\"Method not allowed\"}");
            return;
        }

        String body = readBody(exchange.getRequestBody());
        String serviceId = extractJsonField(body, "serviceId");
        String customerName = extractJsonField(body, "customerName");
        String phone = extractJsonField(body, "phone");
        String locality = extractJsonField(body, "locality");
        String preferredDate = extractJsonField(body, "preferredDate");

        ServicePackage selected = catalog.get(serviceId);
        if (selected == null) {
            sendJson(
                exchange,
                400,
                "{\"error\":\"Invalid serviceId. Use APT-4000, VIL-6500, COM-8500, SAL-M-399, SAL-F-399, PST-699, ACS-699, or FRG-699.\"}"
            );
            return;
        }

        if (customerName.isBlank() || phone.isBlank() || locality.isBlank()) {
            sendJson(exchange, 400, "{\"error\":\"customerName, phone, and locality are required.\"}");
            return;
        }

        String bookingId = "HYD-" + UUID.randomUUID().toString().substring(0, 8).toUpperCase();

        BookingRecord record = new BookingRecord(
            bookingId,
            selected.id(),
            selected.name(),
            customerName,
            phone,
            locality,
            CITY,
            preferredDate.isBlank() ? "To be scheduled" : preferredDate,
            selected.startingPriceInr(),
            CURRENCY,
            "CONFIRMED",
            Instant.now().toString()
        );

        bookings.put(bookingId, record);
        sendJson(exchange, 201, record.toJson());
    }

    private void addCorsHeaders(HttpExchange exchange) {
        exchange.getResponseHeaders().set("Access-Control-Allow-Origin", "*");
        exchange.getResponseHeaders().set("Access-Control-Allow-Methods", "GET, POST, OPTIONS");
        exchange.getResponseHeaders().set("Access-Control-Allow-Headers", "Content-Type");
    }

    private void sendJson(HttpExchange exchange, int statusCode, String payload) throws IOException {
        byte[] bytes = payload.getBytes(StandardCharsets.UTF_8);
        exchange.getResponseHeaders().set("Content-Type", "application/json; charset=UTF-8");
        exchange.sendResponseHeaders(statusCode, bytes.length);
        try (OutputStream os = exchange.getResponseBody()) {
            os.write(bytes);
        }
    }

    private String readBody(InputStream is) throws IOException {
        try (is) {
            return new String(is.readAllBytes(), StandardCharsets.UTF_8);
        }
    }

    private String extractJsonField(String json, String fieldName) {
        Pattern pattern = Pattern.compile("\"" + Pattern.quote(fieldName) + "\"\\s*:\\s*\"([^\"]*)\"");
        Matcher matcher = pattern.matcher(json);
        return matcher.find() ? matcher.group(1).trim() : "";
    }

    private static String escapeJson(String value) {
        return value
            .replace("\\", "\\\\")
            .replace("\"", "\\\"")
            .replace("\n", "\\n")
            .replace("\r", "\\r");
    }

    private static String toJsonArray(List<String> items) {
        StringBuilder sb = new StringBuilder("[");
        for (int i = 0; i < items.size(); i++) {
            if (i > 0) sb.append(",");
            sb.append("\"").append(escapeJson(items.get(i))).append("\"");
        }
        sb.append("]");
        return sb.toString();
    }

    record ServicePackage(
        String id,
        String name,
        int startingPriceInr,
        String description,
        List<String> approvedProducts,
        List<String> industryStandards
    ) {
        String toJson() {
            return "{"
                + "\"id\":\"" + escapeJson(id) + "\","
                + "\"name\":\"" + escapeJson(name) + "\","
                + "\"startingPriceInr\":" + startingPriceInr + ","
                + "\"description\":\"" + escapeJson(description) + "\","
                + "\"approvedProducts\":" + toJsonArray(approvedProducts) + ","
                + "\"industryStandards\":" + toJsonArray(industryStandards)
                + "}";
        }
    }

    record BookingRecord(
        String bookingId,
        String serviceId,
        String serviceName,
        String customerName,
        String phone,
        String locality,
        String city,
        String preferredDate,
        int estimatedPriceInr,
        String currency,
        String status,
        String createdAt
    ) {
        String toJson() {
            return "{"
                + "\"bookingId\":\"" + escapeJson(bookingId) + "\","
                + "\"serviceId\":\"" + escapeJson(serviceId) + "\","
                + "\"serviceName\":\"" + escapeJson(serviceName) + "\","
                + "\"customerName\":\"" + escapeJson(customerName) + "\","
                + "\"phone\":\"" + escapeJson(phone) + "\","
                + "\"locality\":\"" + escapeJson(locality) + "\","
                + "\"city\":\"" + escapeJson(city) + "\","
                + "\"preferredDate\":\"" + escapeJson(preferredDate) + "\","
                + "\"estimatedPriceInr\":" + estimatedPriceInr + ","
                + "\"currency\":\"" + escapeJson(currency) + "\","
                + "\"status\":\"" + escapeJson(status) + "\","
                + "\"createdAt\":\"" + escapeJson(createdAt) + "\""
                + "}";
        }
    }
}

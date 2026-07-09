BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp
Kỹ thuật Chain-of-thought - CoT
1. Phần giải thích về tầm quan trọng của thứ tự ưu tiên tính toán
Trong các nghiệp vụ kế toán, tài chính và thương mại điện tử, thứ tự tính toán có ảnh hưởng trực tiếp đến số tiền cuối cùng mà khách hàng phải trả, số thuế phải nộp và doanh thu thực nhận của doanh nghiệp. Với bài toán thanh toán đơn hàng, nếu áp dụng sai thứ tự giữa giảm giá sản phẩm, coupon, chiết khấu thành viên, VAT và phí vận chuyển thì kết quả có thể bị sai lệch lớn.

Ví dụ, nếu hệ thống tính VAT trước khi trừ chiết khấu thì khách hàng có thể bị tính thuế cao hơn thực tế. Ngược lại, nếu miễn phí vận chuyển dựa trên tổng tiền chưa trừ khuyến mãi thì doanh nghiệp có thể bị thất thoát chi phí vận hành. Vì vậy, prompt dùng cho AI không nên chỉ yêu cầu “viết code tính tổng tiền”, mà cần bắt AI phân tích từng bước, xác định thứ tự ưu tiên, liệt kê công thức và chạy thử bằng tay trước khi sinh mã nguồn.

Kỹ thuật Chain-of-thought trong bài này được áp dụng ở dạng yêu cầu AI trình bày quy trình tính toán có thể kiểm chứng: xác định thứ tự nghiệp vụ, viết công thức, dry-run với dữ liệu cụ thể, sau đó mới sinh class Java dùng BigDecimal để tránh sai số tiền tệ.

2. Nội dung Prompt CoT do tôi thiết kế
Hãy đóng vai trò là Senior Backend Developer kiêm Business Analyst cho hệ thống thương mại điện tử SpeedyCart.

Bối cảnh:
Tôi cần xây dựng thuật toán tính tổng tiền cuối cùng khi khách hàng thanh toán đơn hàng. Bài toán có nhiều quy tắc khuyến mãi và tài chính, nếu áp dụng sai thứ tự thì sẽ tính sai tiền, sai thuế VAT hoặc gây thất thoát doanh thu.

Nhiệm vụ:
Thiết kế thuật toán và class Java OrderCalculator có phương thức calculateTotal(Order order) để tính tổng tiền cuối cùng của đơn hàng.

Quy tắc nghiệp vụ:
1. Tính tổng tiền gốc của toàn bộ sản phẩm trong giỏ hàng.
2. Áp dụng giảm giá trực tiếp trên từng sản phẩm nếu sản phẩm đó có Product Discount.
3. Áp dụng Coupon Code sau khi đã trừ giảm giá sản phẩm.
   - Coupon mặc định: giảm 10% tổng đơn nhưng tối đa 100,000 VND.
   - Chỉ áp dụng nếu tổng tiền sau giảm giá sản phẩm đạt tối thiểu 500,000 VND.
   - Nếu case kiểm thử đưa coupon dạng số tiền cố định, hãy nêu rõ giả định và tính theo coupon cố định đó.
4. Áp dụng Loyalty Discount sau coupon:
   - Gold giảm 5%.
   - Platinum giảm 10%.
   - Tính trên tổng tiền đã trừ coupon.
5. Cộng VAT 10% tính trên tổng tiền sau khi đã trừ toàn bộ chiết khấu.
6. Cộng phí vận chuyển:
   - Mặc định 30,000 VND cho khoảng cách đến 10km.
   - Mỗi km tiếp theo cộng 5,000 VND.
   - Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế lớn hơn 1,000,000 VND.

Yêu cầu suy luận theo từng bước:
Đừng viết code ngay. Hãy thực hiện lần lượt các bước sau:
1. Phân tích thứ tự ưu tiên đúng của các phép tính và giải thích vì sao thứ tự đó hợp lý.
2. Liệt kê công thức chi tiết cho từng bước.
3. Dry-run bằng văn bản với ca kiểm thử sau:
   - Sản phẩm A: 2 sản phẩm, giá gốc 400,000 VND/sản phẩm, giảm giá trực tiếp 10%.
   - Sản phẩm B: 1 sản phẩm, giá gốc 300,000 VND, không giảm.
   - Coupon: giảm cố định 50,000 VND, điều kiện đơn hàng tối thiểu 500,000 VND.
   - Khách hàng hạng Gold, giảm 5%.
   - Địa chỉ nhận hàng cách kho 12km.
4. Sau khi dry-run xong, sinh mã nguồn Java hoàn chỉnh gồm class OrderCalculator và các model cần thiết ở mức tối giản.

Ràng buộc kỹ thuật:
- Sử dụng Java 17.
- Sử dụng BigDecimal cho toàn bộ phép tính tiền tệ.
- Không dùng double/float để tính tiền.
- Có validate dữ liệu đầu vào cơ bản.
- Có comment tiếng Việt ở các đoạn logic quan trọng.
- Kết quả tiền tệ làm tròn về 0 chữ số thập phân theo đơn vị VND bằng RoundingMode.HALF_UP.

Định dạng đầu ra:
1. Phân tích logic nghiệp vụ theo từng bước.
2. Bảng hoặc danh sách công thức tính.
3. Dry-run chi tiết với kết quả cuối cùng.
4. Mã nguồn Java trong khối markdown code.
3. Minh chứng chạy thực tế: Text log phản hồi của AI
3.1. Phân tích logic nghiệp vụ theo từng bước
Để tính tổng tiền cuối cùng của đơn hàng, hệ thống cần áp dụng các bước theo đúng thứ tự nghiệp vụ. Thứ tự hợp lý là:

Tính tổng tiền gốc
Đây là giá trị ban đầu của toàn bộ sản phẩm trước mọi ưu đãi.

Áp dụng giảm giá sản phẩm
Giảm giá sản phẩm là ưu đãi gắn trực tiếp với từng mặt hàng, nên cần trừ trước khi xét các ưu đãi cấp đơn hàng.

Áp dụng coupon
Coupon được áp dụng trên tổng tiền sau khi sản phẩm đã giảm giá. Điều kiện tối thiểu 500,000 VND cũng nên được kiểm tra trên tổng tiền sau giảm giá sản phẩm.

Áp dụng chiết khấu thành viên
Loyalty Discount được tính sau coupon vì đây là ưu đãi theo hạng thành viên dựa trên số tiền còn lại của đơn hàng.

Tính VAT
VAT 10% được tính trên số tiền sau khi đã trừ tất cả các loại chiết khấu. Nếu tính VAT trước chiết khấu sẽ làm khách hàng bị tính thuế cao hơn.

Tính phí vận chuyển
Phí vận chuyển được cộng sau cùng. Điều kiện miễn phí vận chuyển dựa trên tổng tiền sau chiết khấu và trước thuế.

3.2. Công thức tính chi tiết
Bước 1: Tổng tiền gốc
originalSubtotal = Σ(unitPrice × quantity)

Bước 2: Tổng tiền sau giảm giá sản phẩm
itemPriceAfterDiscount = unitPrice × (1 - productDiscountRate)
subtotalAfterProductDiscount = Σ(itemPriceAfterDiscount × quantity)

Bước 3: Coupon
Nếu subtotalAfterProductDiscount >= couponMinimumOrderAmount:
    Nếu coupon là giảm cố định:
        couponDiscount = min(couponAmount, subtotalAfterProductDiscount)
    Nếu coupon là giảm theo phần trăm:
        couponDiscount = min(subtotalAfterProductDiscount × couponRate, maxCouponAmount)
Ngược lại:
    couponDiscount = 0

subtotalAfterCoupon = subtotalAfterProductDiscount - couponDiscount

Bước 4: Loyalty Discount
Gold: loyaltyRate = 5%
Platinum: loyaltyRate = 10%
loyaltyDiscount = subtotalAfterCoupon × loyaltyRate
subtotalBeforeTax = subtotalAfterCoupon - loyaltyDiscount

Bước 5: VAT
vat = subtotalBeforeTax × 10%

Bước 6: Shipping Fee
Nếu subtotalBeforeTax > 1,000,000:
    shippingFee = 0
Ngược lại:
    Nếu distanceKm <= 10:
        shippingFee = 30,000
    Nếu distanceKm > 10:
        shippingFee = 30,000 + (distanceKm - 10) × 5,000

Bước 7: Tổng tiền cuối cùng
finalTotal = subtotalBeforeTax + vat + shippingFee
3.3. Dry-run với ca kiểm thử cụ thể
Dữ liệu đầu vào
Sản phẩm A:
- Số lượng: 2
- Giá gốc: 400,000 VND/sản phẩm
- Giảm giá trực tiếp: 10%

Sản phẩm B:
- Số lượng: 1
- Giá gốc: 300,000 VND
- Không giảm giá

Coupon:
- Giảm cố định: 50,000 VND
- Điều kiện đơn hàng tối thiểu: 500,000 VND

Khách hàng:
- Hạng Gold
- Loyalty Discount: 5%

Khoảng cách giao hàng:
- 12km
Bước 1: Tính tổng tiền gốc
Sản phẩm A = 400,000 × 2 = 800,000 VND
Sản phẩm B = 300,000 × 1 = 300,000 VND

Tổng tiền gốc = 800,000 + 300,000 = 1,100,000 VND
Bước 2: Áp dụng giảm giá sản phẩm
Sản phẩm A giảm 10%:
Giảm giá mỗi sản phẩm A = 400,000 × 10% = 40,000 VND
Giá sau giảm của mỗi sản phẩm A = 400,000 - 40,000 = 360,000 VND

Tổng tiền sản phẩm A sau giảm = 360,000 × 2 = 720,000 VND
Tổng tiền sản phẩm B sau giảm = 300,000 VND

Tổng tiền sau giảm giá sản phẩm = 720,000 + 300,000 = 1,020,000 VND
Bước 3: Áp dụng coupon
Điều kiện coupon: đơn hàng tối thiểu 500,000 VND
Tổng tiền sau giảm giá sản phẩm = 1,020,000 VND

Vì 1,020,000 >= 500,000 nên coupon được áp dụng.
Coupon giảm cố định = 50,000 VND

Tổng tiền sau coupon = 1,020,000 - 50,000 = 970,000 VND
Bước 4: Áp dụng chiết khấu thành viên Gold
Khách hàng hạng Gold được giảm 5%.

Loyalty Discount = 970,000 × 5% = 48,500 VND
Tổng tiền sau loyalty discount = 970,000 - 48,500 = 921,500 VND
Bước 5: Tính VAT
VAT = 921,500 × 10% = 92,150 VND
Bước 6: Tính phí vận chuyển
Điều kiện miễn phí vận chuyển:
Tổng tiền sau chiết khấu và trước thuế phải lớn hơn 1,000,000 VND.

Tổng tiền sau chiết khấu và trước thuế = 921,500 VND
Vì 921,500 <= 1,000,000 nên không được miễn phí vận chuyển.

Khoảng cách = 12km
Phí mặc định cho 10km đầu = 30,000 VND
Số km vượt thêm = 12 - 10 = 2km
Phí vượt thêm = 2 × 5,000 = 10,000 VND

Phí vận chuyển = 30,000 + 10,000 = 40,000 VND
Bước 7: Tổng tiền cuối cùng
Tổng tiền cuối cùng = 921,500 + 92,150 + 40,000 = 1,053,650 VND
Kết quả cuối cùng
Khách hàng cần thanh toán: 1,053,650 VND
3.4. Mã nguồn Java OrderCalculator hoàn chỉnh
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;
import java.util.Objects;

public class OrderCalculator {

    private static final BigDecimal ZERO = BigDecimal.ZERO;
    private static final BigDecimal ONE = BigDecimal.ONE;
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal FREE_SHIPPING_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");
    private static final BigDecimal BASE_DISTANCE_KM = new BigDecimal("10");
    private static final BigDecimal EXTRA_FEE_PER_KM = new BigDecimal("5000");

    public CalculationResult calculateTotal(Order order) {
        validateOrder(order);

        BigDecimal originalSubtotal = calculateOriginalSubtotal(order.items());
        BigDecimal subtotalAfterProductDiscount = calculateSubtotalAfterProductDiscount(order.items());
        BigDecimal couponDiscount = calculateCouponDiscount(subtotalAfterProductDiscount, order.coupon());
        BigDecimal subtotalAfterCoupon = subtotalAfterProductDiscount.subtract(couponDiscount);
        BigDecimal loyaltyDiscount = calculateLoyaltyDiscount(subtotalAfterCoupon, order.loyaltyTier());
        BigDecimal subtotalBeforeTax = subtotalAfterCoupon.subtract(loyaltyDiscount);
        BigDecimal vat = subtotalBeforeTax.multiply(VAT_RATE);
        BigDecimal shippingFee = calculateShippingFee(subtotalBeforeTax, order.distanceKm());
        BigDecimal finalTotal = subtotalBeforeTax.add(vat).add(shippingFee);

        return new CalculationResult(
                money(originalSubtotal),
                money(subtotalAfterProductDiscount),
                money(couponDiscount),
                money(loyaltyDiscount),
                money(subtotalBeforeTax),
                money(vat),
                money(shippingFee),
                money(finalTotal)
        );
    }

    private BigDecimal calculateOriginalSubtotal(List<OrderItem> items) {
        return items.stream()
                .map(item -> item.product().unitPrice()
                        .multiply(BigDecimal.valueOf(item.quantity())))
                .reduce(ZERO, BigDecimal::add);
    }

    private BigDecimal calculateSubtotalAfterProductDiscount(List<OrderItem> items) {
        return items.stream()
                .map(item -> {
                    Product product = item.product();

                    // Giá sau giảm trực tiếp của từng sản phẩm
                    BigDecimal priceAfterDiscount = product.unitPrice()
                            .multiply(ONE.subtract(product.productDiscountRate()));

                    return priceAfterDiscount.multiply(BigDecimal.valueOf(item.quantity()));
                })
                .reduce(ZERO, BigDecimal::add);
    }

    private BigDecimal calculateCouponDiscount(BigDecimal subtotalAfterProductDiscount, Coupon coupon) {
        if (coupon == null) {
            return ZERO;
        }

        if (subtotalAfterProductDiscount.compareTo(coupon.minimumOrderAmount()) < 0) {
            return ZERO;
        }

        BigDecimal discount;

        if (coupon.type() == CouponType.FIXED_AMOUNT) {
            discount = coupon.value();
        } else {
            discount = subtotalAfterProductDiscount.multiply(coupon.value());

            if (coupon.maxDiscountAmount() != null) {
                discount = discount.min(coupon.maxDiscountAmount());
            }
        }

        // Không cho phép coupon lớn hơn giá trị đơn hàng sau giảm giá sản phẩm
        return discount.min(subtotalAfterProductDiscount);
    }

    private BigDecimal calculateLoyaltyDiscount(BigDecimal subtotalAfterCoupon, LoyaltyTier loyaltyTier) {
        if (loyaltyTier == null) {
            return ZERO;
        }

        return subtotalAfterCoupon.multiply(loyaltyTier.discountRate());
    }

    private BigDecimal calculateShippingFee(BigDecimal subtotalBeforeTax, BigDecimal distanceKm) {
        // Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế lớn hơn 1,000,000 VND
        if (subtotalBeforeTax.compareTo(FREE_SHIPPING_THRESHOLD) > 0) {
            return ZERO;
        }

        if (distanceKm.compareTo(BASE_DISTANCE_KM) <= 0) {
            return BASE_SHIPPING_FEE;
        }

        BigDecimal extraKm = distanceKm.subtract(BASE_DISTANCE_KM)
                .setScale(0, RoundingMode.CEILING);

        return BASE_SHIPPING_FEE.add(extraKm.multiply(EXTRA_FEE_PER_KM));
    }

    private void validateOrder(Order order) {
        Objects.requireNonNull(order, "Order must not be null");
        Objects.requireNonNull(order.items(), "Order items must not be null");

        if (order.items().isEmpty()) {
            throw new IllegalArgumentException("Order must have at least one item");
        }

        if (order.distanceKm() == null || order.distanceKm().compareTo(ZERO) < 0) {
            throw new IllegalArgumentException("Distance must not be null or negative");
        }

        for (OrderItem item : order.items()) {
            if (item == null || item.product() == null) {
                throw new IllegalArgumentException("Order item and product must not be null");
            }

            if (item.quantity() <= 0) {
                throw new IllegalArgumentException("Quantity must be greater than zero");
            }

            Product product = item.product();

            if (product.unitPrice() == null || product.unitPrice().compareTo(ZERO) < 0) {
                throw new IllegalArgumentException("Product price must not be null or negative");
            }

            if (product.productDiscountRate() == null
                    || product.productDiscountRate().compareTo(ZERO) < 0
                    || product.productDiscountRate().compareTo(ONE) > 0) {
                throw new IllegalArgumentException("Product discount rate must be between 0 and 1");
            }
        }
    }

    private BigDecimal money(BigDecimal value) {
        return value.setScale(0, RoundingMode.HALF_UP);
    }

    public record Product(
            String name,
            BigDecimal unitPrice,
            BigDecimal productDiscountRate
    ) {
    }

    public record OrderItem(
            Product product,
            int quantity
    ) {
    }

    public record Coupon(
            CouponType type,
            BigDecimal value,
            BigDecimal minimumOrderAmount,
            BigDecimal maxDiscountAmount
    ) {
    }

    public enum CouponType {
        FIXED_AMOUNT,
        PERCENTAGE
    }

    public enum LoyaltyTier {
        NONE(new BigDecimal("0")),
        GOLD(new BigDecimal("0.05")),
        PLATINUM(new BigDecimal("0.10"));

        private final BigDecimal discountRate;

        LoyaltyTier(BigDecimal discountRate) {
            this.discountRate = discountRate;
        }

        public BigDecimal discountRate() {
            return discountRate;
        }
    }

    public record Order(
            List<OrderItem> items,
            Coupon coupon,
            LoyaltyTier loyaltyTier,
            BigDecimal distanceKm
    ) {
    }

    public record CalculationResult(
            BigDecimal originalSubtotal,
            BigDecimal subtotalAfterProductDiscount,
            BigDecimal couponDiscount,
            BigDecimal loyaltyDiscount,
            BigDecimal subtotalBeforeTax,
            BigDecimal vat,
            BigDecimal shippingFee,
            BigDecimal finalTotal
    ) {
    }

    public static void main(String[] args) {
        OrderCalculator calculator = new OrderCalculator();

        Product productA = new Product(
                "Product A",
                new BigDecimal("400000"),
                new BigDecimal("0.10")
        );

        Product productB = new Product(
                "Product B",
                new BigDecimal("300000"),
                new BigDecimal("0")
        );

        Coupon coupon = new Coupon(
                CouponType.FIXED_AMOUNT,
                new BigDecimal("50000"),
                new BigDecimal("500000"),
                null
        );

        Order order = new Order(
                List.of(
                        new OrderItem(productA, 2),
                        new OrderItem(productB, 1)
                ),
                coupon,
                LoyaltyTier.GOLD,
                new BigDecimal("12")
        );

        CalculationResult result = calculator.calculateTotal(order);

        System.out.println("Original subtotal: " + result.originalSubtotal() + " VND");
        System.out.println("Subtotal after product discount: " + result.subtotalAfterProductDiscount() + " VND");
        System.out.println("Coupon discount: " + result.couponDiscount() + " VND");
        System.out.println("Loyalty discount: " + result.loyaltyDiscount() + " VND");
        System.out.println("Subtotal before tax: " + result.subtotalBeforeTax() + " VND");
        System.out.println("VAT: " + result.vat() + " VND");
        System.out.println("Shipping fee: " + result.shippingFee() + " VND");
        System.out.println("Final total: " + result.finalTotal() + " VND");
    }
}
4. Kết luận
Prompt CoT trong bài này giúp AI không viết code ngay mà phải phân tích nghiệp vụ theo từng bước. Điều này đặc biệt quan trọng với bài toán khuyến mãi phức tạp vì mỗi loại giảm giá có phạm vi áp dụng khác nhau. Product Discount áp dụng trên từng sản phẩm, Coupon áp dụng trên tổng đơn sau giảm giá sản phẩm, Loyalty Discount áp dụng sau coupon, VAT tính sau toàn bộ chiết khấu và phí vận chuyển cộng sau cùng.

Với ca kiểm thử đã cho, tổng tiền cuối cùng khách hàng cần thanh toán là:

1,053,650 VND
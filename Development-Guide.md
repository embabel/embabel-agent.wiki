# Development Guide

This comprehensive guide walks you through building sophisticated agents with Embabel, from your first simple agent to complex multi-step workflows.

## Local-First Development (No API Keys Required!)

Embabel embraces **local-first development** - you can build sophisticated agents without any external dependencies or API keys.

### Why Local Models?
- **🚀 Zero setup friction** - No API key registration or billing setup
- **💰 No costs** - All processing happens locally
- **🔒 Complete privacy** - Your data never leaves your machine
- **⚡ Fast iteration** - No network latency or rate limits
- **🌐 Works offline** - Develop anywhere, anytime

### Ollama Setup (Recommended)

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull models for different use cases
ollama pull llama3.2          # General purpose (7B parameters)
ollama pull llama3.2:1b        # Lightweight (1B parameters) 
ollama pull codellama          # Code-focused tasks
ollama pull mistral            # Alternative general model

# Start Ollama server
ollama serve
```

### Local Model Agent Example

```kotlin
@SpringBootApplication
@EnableAgents  // Automatically discovers Ollama models
class LocalFirstApplication

fun main(args: Array<String>) {
    runApplication<LocalFirstApplication>(*args)
}

@Agent(description = "Code analysis agent using local models")
class CodeAnalysisAgent {
    
    @Action
    fun analyzeCode(
        code: String,
        context: OperationContext
    ): CodeAnalysis {
        // Uses best available local model automatically
        return context.ai().withDefaultLlm()
            .createObject("""
                Analyze this code for:
                - Potential bugs
                - Performance issues  
                - Code quality suggestions
                
                Code:
                $code
            """.trimIndent())
    }
    
    @Action
    fun generateTests(
        code: String,
        context: OperationContext
    ): TestSuite {
        // Use code-specific model if available
        return context.ai()
            .withLlm(LlmOptions.withModel("codellama"))
            .createObject("Generate comprehensive unit tests for: $code")
    }
}
```

### Local Model Selection Strategy

```kotlin
@Agent
class SmartLocalAgent {
    
    @Action
    fun quickTask(input: String, context: OperationContext): QuickResult {
        // Use lightweight model for simple tasks
        return context.ai()
            .withLlm(LlmOptions.withModel("llama3.2:1b"))  // Fast, efficient
            .createObject("Quick analysis: $input")
    }
    
    @Action
    fun complexReasoning(problem: String, context: OperationContext): DetailedSolution {
        // Use larger model for complex reasoning
        return context.ai()
            .withLlm(LlmOptions.withModel("llama3.2"))  // More capable
            .createObject("Detailed solution for: $problem")
    }
    
    @Action
    fun codeGeneration(requirements: String, context: OperationContext): CodeSolution {
        // Use specialized code model
        return context.ai()
            .withLlm(LlmOptions.withModel("codellama"))  // Code-optimized
            .createObject("Generate code for: $requirements")
    }
}
```

### Hybrid Approach (Best of Both Worlds)

Start local, optionally enhance with cloud:

```kotlin
@Agent
class HybridAgent {
    
    @Action
    fun processRequest(request: String, context: OperationContext): ProcessedResult {
        return try {
            // Try local model first (fast, private, free)
            context.ai()
                .withLlm(LlmOptions.withModel("llama3.2"))
                .createObject("Process: $request")
        } catch (e: Exception) {
            logger.info("Local model unavailable, trying cloud fallback")
            
            // Fallback to cloud if available and needed
            context.ai().withDefaultLlm()  // Uses cloud models if API keys set
                .createObject("Process: $request")
        }
    }
}
```

## Agent Development Philosophy

Embabel follows **Domain Driven Design** principles where your business domain objects are rich, behavioral entities that inform agent actions and goals. This creates more maintainable and testable agent systems.

### The Order Processing Analogy 📦

Think of building an e-commerce order processing system:

- **Traditional approach**: Sequential workflow (validate → charge → fulfill → ship)
- **Embabel approach**: Intelligent agent that adapts based on order type, inventory, customer status, and business rules

The agent might discover: VIP customer + backordered item = expedited sourcing + priority fulfillment, a workflow you never explicitly programmed.

## Setting Up Your Development Environment

### Project Structure
```
my-agent-project/
├── src/main/kotlin/
│   ├── agents/                 # Agent implementations
│   ├── domain/                 # Domain model classes
│   ├── actions/                # Standalone action classes (optional)
│   ├── conditions/             # Custom condition classes (optional) 
│   ├── config/                 # Spring configuration
│   └── services/               # Supporting services
├── src/test/kotlin/           # Test classes
├── src/main/resources/
│   ├── application.yml        # Configuration
│   └── agent-platform.properties  # Platform settings
└── pom.xml                    # Maven dependencies
```

### Maven Dependencies
```xml
<dependency>
    <groupId>com.embabel.agent</groupId>
    <artifactId>embabel-agent-starter</artifactId>
    <version>${embabel-agent.version}</version>
</dependency>

<!-- For testing -->
<dependency>
    <groupId>com.embabel.agent</groupId>
    <artifactId>embabel-agent-test-support</artifactId>
    <version>${embabel-agent.version}</version>
    <scope>test</scope>
</dependency>
```

## Step 1: Design Your Domain Model

Start with rich domain objects that represent your business concepts. These will inform your agent's actions and provide type safety.

### Example: E-commerce Order Processing

```kotlin
@JsonClassDescription("Customer order with items and preferences")
data class CustomerOrder(
    val orderId: String,
    val customerId: String,
    val items: List<OrderItem>,
    val shippingAddress: Address,
    val paymentMethod: PaymentMethod,
    val orderDate: LocalDateTime = LocalDateTime.now()
) {
    // Domain behavior exposed to agents
    @Tool("Calculate total order value including taxes")
    fun calculateTotal(): Money {
        val subtotal = items.sumOf { it.price * it.quantity }
        val tax = subtotal * 0.08 // 8% tax rate
        return Money(subtotal + tax)
    }
    
    @Tool("Check if this is a VIP customer order")
    fun isVipCustomer(): Boolean {
        // Business logic for VIP determination
        return calculateTotal().amount > 1000.0 || customerId.startsWith("VIP")
    }
    
    @Tool("Determine if order contains hazardous materials")
    fun containsHazardousMaterials(): Boolean {
        return items.any { it.isHazardous }
    }
}

data class OrderItem(
    val productId: String,
    val name: String,
    val price: Money,
    val quantity: Int,
    val isHazardous: Boolean = false
)

data class InventoryCheck(
    val productId: String,
    val availableQuantity: Int,
    val expectedRestockDate: LocalDate?
)

data class PaymentResult(
    val success: Boolean,
    val transactionId: String?,
    val errorMessage: String?
)

data class FulfillmentPlan(
    val orderId: String,
    val warehouseAssignments: List<WarehouseAssignment>,
    val estimatedFulfillmentDate: LocalDate,
    val shippingMethod: ShippingMethod
)
```

### Domain Model Best Practices

1. **Use Jackson annotations** to help LLMs understand structure
2. **Add @Tool methods** for domain behavior that agents might need
3. **Keep objects immutable** where possible
4. **Use value objects** for concepts like Money, Address, etc.
5. **Include validation** with bean validation annotations

## Step 2: Create Your First Agent

### Simple Order Processing Agent

```kotlin
@Agent(description = "Processes customer orders from validation through fulfillment")
class OrderProcessingAgent(
    private val inventoryService: InventoryService,
    private val paymentService: PaymentService,
    private val fulfillmentService: FulfillmentService,
    private val customerService: CustomerService
) {
    
    @Action
    fun validateOrder(
        order: CustomerOrder,
        context: OperationContext
    ): OrderValidation {
        return context.ai()
            .withDefaultLlm()
            .createObject("""
                Validate this customer order for potential issues:
                - Check for suspicious patterns
                - Verify shipping address format  
                - Validate item quantities are reasonable
                
                Order details: $order
                
                Return validation results with any concerns noted.
            """.trimIndent())
    }
    
    @Action
    fun checkInventory(order: CustomerOrder): List<InventoryCheck> {
        return order.items.map { item ->
            val available = inventoryService.getAvailableQuantity(item.productId)
            InventoryCheck(
                productId = item.productId,
                availableQuantity = available,
                expectedRestockDate = if (available < item.quantity) {
                    inventoryService.getExpectedRestockDate(item.productId)
                } else null
            )
        }
    }
    
    @Action
    fun processPayment(
        order: CustomerOrder,
        validation: OrderValidation
    ): PaymentResult {
        return if (validation.isValid) {
            paymentService.processPayment(
                order.paymentMethod, 
                order.calculateTotal()
            )
        } else {
            PaymentResult(
                success = false, 
                transactionId = null,
                errorMessage = "Order validation failed: ${validation.issues}"
            )
        }
    }
    
    @Action
    @ConditionalOnCondition("hasInventoryAvailable")
    fun createFulfillmentPlan(
        order: CustomerOrder,
        inventoryChecks: List<InventoryCheck>
    ): FulfillmentPlan {
        return fulfillmentService.createOptimalFulfillmentPlan(order, inventoryChecks)
    }
    
    @AchievesGoal(
        description = "Complete order processing from validation through fulfillment planning",
        export = @Export(remote = true, name = "processCustomerOrder")
    )
    @Action
    fun completeOrderProcessing(
        order: CustomerOrder,
        validation: OrderValidation,
        payment: PaymentResult,
        fulfillmentPlan: FulfillmentPlan,
        context: OperationContext
    ): ProcessedOrder {
        return context.ai()
            .withDefaultLlm()
            .createObject("""
                Create a comprehensive order processing summary:
                
                Original Order: $order
                Validation: $validation  
                Payment: $payment
                Fulfillment Plan: $fulfillmentPlan
                
                Generate a complete ProcessedOrder with:
                - Status summary
                - Next steps for customer
                - Internal tracking information
                - Any special handling requirements
            """.trimIndent())
    }
}
```

### Supporting Domain Classes

```kotlin
data class OrderValidation(
    val isValid: Boolean,
    val issues: List<String> = emptyList(),
    val riskScore: Double = 0.0
)

data class ProcessedOrder(
    val originalOrder: CustomerOrder,
    val status: OrderStatus,
    val customerMessage: String,
    val internalNotes: String,
    val trackingNumber: String?,
    val estimatedDelivery: LocalDate?
)

enum class OrderStatus {
    VALIDATED,
    PAYMENT_PROCESSED, 
    FULFILLMENT_PLANNED,
    COMPLETED,
    FAILED
}
```

## Step 3: Add Custom Conditions

Create explicit business rules that govern action execution:

```kotlin
@Component
class OrderProcessingConditions {
    
    @Condition("Check if inventory is available for all items")
    fun hasInventoryAvailable(
        order: CustomerOrder,
        inventoryChecks: List<InventoryCheck>
    ): Boolean {
        return order.items.all { orderItem ->
            val inventoryCheck = inventoryChecks.find { it.productId == orderItem.productId }
            inventoryCheck?.availableQuantity ?: 0 >= orderItem.quantity
        }
    }
    
    @Condition("Verify customer payment method is valid")
    fun hasValidPaymentMethod(order: CustomerOrder): Boolean {
        return when (order.paymentMethod) {
            is CreditCard -> order.paymentMethod.expiryDate.isAfter(LocalDate.now())
            is BankAccount -> order.paymentMethod.isVerified
            else -> false
        }
    }
    
    @Condition("Check if VIP customer gets priority processing")
    fun requiresPriorityProcessing(order: CustomerOrder): Boolean {
        return order.isVipCustomer() || order.containsHazardousMaterials()
    }
}
```

## Step 4: Implement Supporting Services

Create Spring services that your agents depend on:

```kotlin
@Service
class InventoryService {
    
    fun getAvailableQuantity(productId: String): Int {
        // Real implementation would query database
        return when (productId) {
            "LAPTOP-001" -> 15
            "MOUSE-002" -> 0  // Out of stock
            else -> 5
        }
    }
    
    fun getExpectedRestockDate(productId: String): LocalDate? {
        return if (getAvailableQuantity(productId) == 0) {
            LocalDate.now().plusWeeks(2)
        } else null
    }
}

@Service
class PaymentService {
    
    fun processPayment(paymentMethod: PaymentMethod, amount: Money): PaymentResult {
        return try {
            // Simulate payment processing
            when (paymentMethod) {
                is CreditCard -> {
                    if (paymentMethod.expiryDate.isBefore(LocalDate.now())) {
                        PaymentResult(false, null, "Credit card expired")
                    } else {
                        PaymentResult(true, "TXN-${UUID.randomUUID()}", null)
                    }
                }
                else -> PaymentResult(false, null, "Unsupported payment method")
            }
        } catch (e: Exception) {
            PaymentResult(false, null, "Payment processing error: ${e.message}")
        }
    }
}

@Service
class FulfillmentService {
    
    fun createOptimalFulfillmentPlan(
        order: CustomerOrder,
        inventoryChecks: List<InventoryCheck>
    ): FulfillmentPlan {
        val shippingMethod = if (order.isVipCustomer()) {
            ShippingMethod.EXPRESS
        } else {
            ShippingMethod.STANDARD
        }
        
        return FulfillmentPlan(
            orderId = order.orderId,
            warehouseAssignments = assignWarehouses(order, inventoryChecks),
            estimatedFulfillmentDate = calculateFulfillmentDate(shippingMethod),
            shippingMethod = shippingMethod
        )
    }
    
    private fun assignWarehouses(
        order: CustomerOrder,
        inventoryChecks: List<InventoryCheck>
    ): List<WarehouseAssignment> {
        // Simplified warehouse assignment logic
        return order.items.map { item ->
            WarehouseAssignment(
                productId = item.productId,
                warehouseId = "WAREHOUSE-MAIN",
                quantity = item.quantity
            )
        }
    }
    
    private fun calculateFulfillmentDate(shippingMethod: ShippingMethod): LocalDate {
        return when (shippingMethod) {
            ShippingMethod.EXPRESS -> LocalDate.now().plusDays(1)
            ShippingMethod.STANDARD -> LocalDate.now().plusDays(3)
            ShippingMethod.ECONOMY -> LocalDate.now().plusWeeks(1)
        }
    }
}
```

## Step 5: Configuration

### Application Configuration
```yaml
# application.yml
embabel:
  agent:
    logging:
      personality: starwars
      verbosity: info
    platform:
      test:
        mockMode: false  # Use real services

spring:
  application:
    name: order-processing-agent
  
# Business configuration
order-processing:
  vip-threshold: 1000.0
  tax-rate: 0.08
  default-currency: USD
```

### Agent Configuration
```kotlin
@Configuration
@EnableConfigurationProperties(OrderProcessingProperties::class)
class OrderProcessingConfiguration {
    
    @Bean
    fun orderProcessingAgent(
        inventoryService: InventoryService,
        paymentService: PaymentService,
        fulfillmentService: FulfillmentService,
        customerService: CustomerService
    ): OrderProcessingAgent {
        return OrderProcessingAgent(
            inventoryService, 
            paymentService, 
            fulfillmentService, 
            customerService
        )
    }
}

@ConfigurationProperties("order-processing")
data class OrderProcessingProperties(
    var vipThreshold: Double = 1000.0,
    var taxRate: Double = 0.08,
    var defaultCurrency: String = "USD"
)
```

## Step 6: Testing Your Agent

### Unit Testing Individual Actions

```kotlin
@ExtendWith(MockitoExtension::class)
class OrderProcessingAgentTest {
    
    @Mock
    private lateinit var inventoryService: InventoryService
    
    @Mock
    private lateinit var paymentService: PaymentService
    
    @InjectMocks
    private lateinit var agent: OrderProcessingAgent
    
    @Test
    fun `should validate order with LLM integration`() {
        val context = FakeOperationContext()
        context.expectResponse(OrderValidation(
            isValid = true,
            issues = emptyList(),
            riskScore = 0.1
        ))
        
        val order = CustomerOrder(
            orderId = "ORD-001",
            customerId = "CUST-001", 
            items = listOf(
                OrderItem("LAPTOP-001", "Gaming Laptop", Money(1500.0), 1)
            ),
            shippingAddress = Address("123 Main St", "Springfield", "IL", "62701"),
            paymentMethod = CreditCard("1234-5678-9012-3456", LocalDate.now().plusYears(2))
        )
        
        val result = agent.validateOrder(order, context)
        
        assertThat(result.isValid).isTrue()
        assertThat(result.riskScore).isLessThan(0.5)
        
        // Verify LLM prompt contains order details
        val prompt = context.llmInvocations.first().prompt
        assertThat(prompt).contains("ORD-001")
        assertThat(prompt).contains("Gaming Laptop")
    }
    
    @Test
    fun `should check inventory for all order items`() {
        `when`(inventoryService.getAvailableQuantity("LAPTOP-001")).thenReturn(10)
        `when`(inventoryService.getAvailableQuantity("MOUSE-002")).thenReturn(0)
        `when`(inventoryService.getExpectedRestockDate("MOUSE-002"))
            .thenReturn(LocalDate.now().plusWeeks(1))
        
        val order = CustomerOrder(
            orderId = "ORD-002",
            customerId = "CUST-002",
            items = listOf(
                OrderItem("LAPTOP-001", "Gaming Laptop", Money(1500.0), 1),
                OrderItem("MOUSE-002", "Gaming Mouse", Money(50.0), 2)
            ),
            shippingAddress = Address("456 Oak Ave", "Portland", "OR", "97201"),
            paymentMethod = CreditCard("9876-5432-1098-7654", LocalDate.now().plusYears(1))
        )
        
        val result = agent.checkInventory(order)
        
        assertThat(result).hasSize(2)
        assertThat(result[0].availableQuantity).isEqualTo(10) // Laptop available
        assertThat(result[1].availableQuantity).isEqualTo(0)  // Mouse out of stock
        assertThat(result[1].expectedRestockDate).isNotNull()
    }
}
```

### Integration Testing the Complete Flow

```kotlin
@SpringBootTest
@TestPropertySource(properties = [
    "embabel.agent.platform.test.mockMode=true"
])
class OrderProcessingAgentIntegrationTest {
    
    @Autowired
    private lateinit var agentPlatform: AgentPlatform
    
    @Autowired
    private lateinit var orderProcessingAgent: OrderProcessingAgent
    
    @Test
    fun `should process complete order workflow`() {
        val order = CustomerOrder(
            orderId = "ORD-INT-001",
            customerId = "VIP-CUSTOMER-001",
            items = listOf(
                OrderItem("LAPTOP-001", "Gaming Laptop", Money(1500.0), 1),
                OrderItem("KEYBOARD-003", "Mechanical Keyboard", Money(200.0), 1)
            ),
            shippingAddress = Address("789 Business Blvd", "Austin", "TX", "78701"),
            paymentMethod = CreditCard("1111-2222-3333-4444", LocalDate.now().plusYears(3))
        )
        
        // Execute the agent in focused mode
        val result = agentPlatform.run(orderProcessingAgent::class, order)
        
        assertThat(result).isInstanceOf<ProcessedOrder>()
        assertThat(result.status).isEqualTo(OrderStatus.COMPLETED)
        assertThat(result.trackingNumber).isNotNull()
        assertThat(result.estimatedDelivery).isAfter(LocalDate.now())
    }
    
    @Test
    fun `should handle out of stock scenarios gracefully`() {
        // Configure test data for out-of-stock scenario
        val order = CustomerOrder(
            orderId = "ORD-OOS-001",
            customerId = "CUST-003",
            items = listOf(
                OrderItem("RARE-ITEM-999", "Limited Edition Item", Money(2000.0), 1)
            ),
            shippingAddress = Address("321 Collector Ave", "Seattle", "WA", "98101"),
            paymentMethod = CreditCard("4444-3333-2222-1111", LocalDate.now().plusYears(2))
        )
        
        // The GOAP planner should adapt to out-of-stock conditions
        val result = agentPlatform.run(orderProcessingAgent::class, order)
        
        // Should either backorder or suggest alternatives
        assertThat(result.customerMessage).contains("out of stock", "backorder", "alternative")
    }
}
```

## Advanced Patterns

### 1. Multi-Step Workflows with Error Handling

```kotlin
@Agent
class AdvancedOrderProcessingAgent {
    
    @Action
    @RetryPolicy(maxAttempts = 3, backoffMs = 1000)
    fun processPaymentWithRetry(order: CustomerOrder): PaymentResult {
        // Automatically retried on failure
    }
    
    @Action  
    @ConditionalOnCondition("orderRequiresManagerApproval")
    fun requestManagerApproval(order: CustomerOrder): ApprovalResult {
        // Only executed for high-value or risky orders
    }
    
    @Action
    @Compensatable(compensateWith = "cancelFulfillment")
    fun createFulfillmentOrder(plan: FulfillmentPlan): FulfillmentOrder {
        // Can be automatically reversed if later steps fail
    }
    
    @CompensationAction
    fun cancelFulfillment(fulfillmentOrder: FulfillmentOrder): CancellationResult {
        // Compensation logic
    }
}
```

### 2. Agent Composition

```kotlin
@Agent
class OrderOrchestrationAgent(
    private val orderProcessingAgent: OrderProcessingAgent,
    private val inventoryAgent: InventoryManagementAgent,
    private val customerServiceAgent: CustomerServiceAgent
) {
    
    @AchievesGoal("Handle complex order scenarios requiring multiple agent coordination")
    @Action
    fun processComplexOrder(
        order: CustomerOrder,
        context: OperationContext
    ): ComplexOrderResult {
        // This agent can orchestrate other agents
        // GOAP will plan the optimal sequence across all available actions
    }
}
```

### 3. Dynamic Action Discovery

```kotlin
@Component
class DynamicOrderActions {
    
    @Action
    @ConditionalOnProperty("order-processing.enable-ai-recommendations", havingValue = "true")
    fun generateAiRecommendations(order: CustomerOrder): ProductRecommendations {
        // Conditionally available based on configuration
    }
    
    @Action
    @ConditionalOnBean(FraudDetectionService::class)
    fun performFraudAnalysis(order: CustomerOrder): FraudAnalysis {
        // Only available if fraud detection service is configured
    }
}
```

## Best Practices

### 1. Domain Model Design
- **Rich objects** with meaningful behavior
- **Immutable data** where possible
- **Clear value objects** for concepts like Money, Address
- **Jackson annotations** to help LLMs understand structure

### 2. Action Design
- **Single responsibility** - each action does one thing well
- **Pure functions** where possible (no side effects)
- **Clear inputs and outputs** with strong types
- **Meaningful names** that describe business intent

### 3. Error Handling
- **Graceful degradation** when services are unavailable
- **Clear error messages** in domain language
- **Compensation actions** for operations that need rollback
- **Retry policies** for transient failures

### 4. Testing Strategy
- **Unit test actions** in isolation with mock dependencies
- **Integration test flows** with real Spring context
- **Use FakeOperationContext** to control LLM responses
- **Test error scenarios** and edge cases

### 5. Configuration Management
- **Environment-specific configs** for different deployment scenarios
- **Externalized secrets** (never hardcode API keys)
- **Property validation** with clear error messages
- **Reasonable defaults** for development

## Next Steps

1. **[Advanced Agent Patterns](Advanced-Agent-Patterns.md)** - Complex workflows and error handling
2. **[Testing Cookbook](Testing-Cookbook.md)** - Comprehensive testing strategies  
3. **[Spring Integration Deep Dive](Spring-Integration.md)** - Advanced Spring Framework usage
4. **[Production Deployment](Production-Deployment.md)** - Deploying agents to production

With these fundamentals, you can build sophisticated agents that intelligently combine actions to achieve complex business goals while maintaining the type safety and testability expected in enterprise applications.

# Interface Registry

| Subsystem | Service | Provided interface | Key method signatures |
|---|---|---|---|
| Common | AuthService | IAuth | registerUser, login, logout, validateToken, getUser |
| Common | NotificationService | INotification | sendNotification, getNotifications |
| Common | PaymentGateway | IPaymentGateway | authorisePayment, capturePayment, refundPayment |
| Common | DataStore | IDataStore | save, find, update, delete, query |
| Owner | RegistrationService | IRegistration | registerOwner, verifyRegistration, getOwnerProfile, updateOwnerProfile |
| Owner | VehicleService | IVehicle | addVehicle, updateVehicle, removeVehicle, getVehicle, listVehicles |
| Owner | BookingService | IBooking | getAvailableSlots, createBooking, rescheduleBooking, cancelBooking, getBooking, getBookingsByOwner |
| Owner | PaymentService | IPayment | createInvoice, processPayment, getPaymentStatus, refundPayment |
| Owner | StatusTrackingService | IStatusTracking | getServiceStatus, getStatusHistory, subscribeStatusUpdates |
| Workshop | TaskService | ITask | listAssignedTasks, getTask, acceptTask, completeTask, assignTask, searchTasks |
| Workshop | RepairService | IRepair, IRepairStatus | updateRepairStatus, recordCompletedWork, getRepairHistory, getRepairStatus, getStatusHistory |
| Workshop | DiagnosisService | IDiagnosis | recordDiagnosis, getDiagnosis, updateDiagnosis |
| ServiceDesk | BookingManagementService | IBookingManagement | createAppointment, updateAppointment, cancelAppointment, listAppointments, getAppointment |
| ServiceDesk | SchedulingService | IScheduling | getMechanicAvailability, findAvailableMechanic, reserveSlot, releaseSlot, getDailySchedule |
| ServiceDesk | TaskAssignmentService | ITaskAssignment | assignTask, reassignTask, getAssignment, listUnassignedJobs |
| ServiceDesk | CustomerNotificationService | ICustomerNotification | sendBookingUpdate, sendReminder, getNotificationHistory |
| Inventory | InventoryService | IInventory | addPart, updatePart, getPart, searchParts, listLowStockParts |
| Inventory | PartsRequestService | IPartsRequest | createPartsRequest, processPartsRequest, getPartsRequest, listPendingRequests |
| Inventory | StockService | IStock | checkAvailability, checkAvailabilityBatch, reserveStock, deductStock, releaseReservation, adjustStock, getStockLevel |
| Inventory | SupplierOrderService | ISupplierOrder | placeSupplierOrder, getSupplierOrder, updateOrderStatus, receiveDelivery |

## Cross-subsystem connectors
- Owner StatusTrackingService -> Workshop RepairService (IRepairStatus)
- Workshop RepairService -> Inventory PartsRequestService (IPartsRequest)
- ServiceDesk BookingManagementService / TaskAssignmentService -> Owner BookingService (IBooking)
- ServiceDesk TaskAssignmentService -> Workshop TaskService (ITask)

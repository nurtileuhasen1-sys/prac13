# prac13
import java.util.Objects;


public interface CarOrderState {
    void selectCar(CarOrder order);
    void confirmOrder(CarOrder order);
    void carArrived(CarOrder order);
    void startTrip(CarOrder order);
    void endTrip(CarOrder order);
    void cancelOrder(CarOrder order);
    void printStatus();
}


public class CarOrder {
    private CarOrderState currentState;
    private final String orderId;
    private final double tripPrice = 250.0;
    private boolean isPaid = false;

    // Инициализация всех возможных состояний
    private final CarOrderState idleState = new IdleState();
    private final CarOrderState carSelectedState = new CarSelectedState();
    private final CarOrderState orderConfirmedState = new OrderConfirmedState();
    private final CarOrderState carArrivedState = new CarArrivedState();
    private final CarOrderState inTripState = new InTripState();
    private final CarOrderState tripCompletedState = new TripCompletedState();
    private final CarOrderState tripCancelledState = new TripCancelledState();

    public CarOrder(String orderId) {
        this.orderId = orderId;
        this.currentState = idleState; // Начальное состояние: Idle
        System.out.println("=== Новый заказ " + orderId + " создан. Цена: " + tripPrice + " руб. ===");
        this.currentState.printStatus();
    }

    public void setState(CarOrderState newState) {
        this.currentState = newState;
        System.out.println("-> Заказ " + orderId + " изменил состояние.");
        this.currentState.printStatus();
    }
    
    // Методы, делегирующие действия текущему состоянию
    public void selectCar() { currentState.selectCar(this); }
    public void confirmOrder() { currentState.confirmOrder(this); }
    public void carArrived() { currentState.carArrived(this); }
    public void startTrip() { currentState.startTrip(this); }
    public void endTrip() { currentState.endTrip(this); }
    public void cancelOrder() { currentState.cancelOrder(this); }
    
    public void pay() {
        if (!isPaid) {
            isPaid = true;
            System.out.println("Оплата " + tripPrice + " руб. успешно произведена.");
        }
    }

    // Геттеры состояний
    public CarOrderState getIdleState() { return idleState; }
    public CarOrderState getCarSelectedState() { return carSelectedState; }
    public CarOrderState getOrderConfirmedState() { return orderConfirmedState; }
    public CarOrderState getCarArrivedState() { return carArrivedState; }
    public CarOrderState getInTripState() { return inTripState; }
    public CarOrderState getTripCompletedState() { return tripCompletedState; }
    public CarOrderState getTripCancelledState() { return tripCancelledState; }
    public boolean isPaid() { return isPaid; }
}



class IdleState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Автомобиль выбран. Ожидание подтверждения.");
        order.setState(order.getCarSelectedState()); // Idle -> CarSelected
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Ошибка: Сначала выберите автомобиль.");
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Ошибка: Нет активного заказа.");
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Ошибка: Поездка не начата.");
    }

    @Override
    public void endTrip(CarOrder order) {
        System.out.println("Ошибка: Нет активной поездки.");
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Нет активного заказа для отмены.");
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Ожидание (Idle)] Система готова к новому заказу.");
    }
}

class CarSelectedState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Автомобиль уже выбран. Подтвердите заказ или измените выбор.");
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Заказ подтвержден. Водитель направляется к вам.");
        order.setState(order.getOrderConfirmedState()); // CarSelected -> OrderConfirmed
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Ошибка: Заказ еще не подтвержден.");
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Ошибка: Заказ еще не подтвержден.");
    }

    @Override
    public void endTrip(CarOrder order) {
        System.out.println("Ошибка: Поездка не начата.");
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Заказ отменен на этапе выбора автомобиля.");
        order.setState(order.getTripCancelledState()); // CarSelected -> TripCancelled
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Выбор автомобиля (CarSelected)] Ожидание подтверждения заказа.");
    }
}

class OrderConfirmedState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Ошибка: Заказ подтвержден. Ожидайте прибытия.");
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Ошибка: Заказ уже подтвержден.");
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Автомобиль прибыл на место посадки.");
        order.setState(order.getCarArrivedState()); // OrderConfirmed -> CarArrived
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Ошибка: Автомобиль еще не прибыл.");
    }

    @Override
    public void endTrip(CarOrder order) {
        System.out.println("Ошибка: Поездка не начата.");
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Заказ отменен. Водитель получит уведомление.");
        order.setState(order.getTripCancelledState()); // OrderConfirmed -> TripCancelled
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Заказ подтвержден (OrderConfirmed)] Автомобиль в пути.");
    }
}

class CarArrivedState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Ошибка: Автомобиль уже прибыл.");
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Ошибка: Заказ уже подтвержден.");
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Автомобиль уже прибыл. Ожидайте посадки.");
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Поездка началась. Приятной дороги!");
        order.setState(order.getInTripState()); // CarArrived -> InTrip
    }

    @Override
    public void endTrip(CarOrder order) {
        System.out.println("Ошибка: Поездка еще не начата.");
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Заказ отменен перед началом поездки.");
        order.setState(order.getTripCancelledState()); // CarArrived -> TripCancelled
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Автомобиль прибыл (CarArrived)] Ожидание посадки клиента.");
    }
}

class InTripState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Ошибка: Вы уже в поездке.");
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Ошибка: Вы уже в поездке.");
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Ошибка: Вы уже в поездке.");
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Ошибка: Поездка уже идет.");
    }

    @Override
    public void endTrip(CarOrder order) {
        System.out.println("Поездка завершена. Ожидание оплаты.");
        order.setState(order.getTripCompletedState()); // InTrip -> TripCompleted
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Невозможно отменить поездку после ее начала.");
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: В поездке (InTrip)] Поездка в процессе.");
    }
}

class TripCompletedState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Транзакция завершена. Начните новый заказ.");
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Транзакция завершена. Начните новый заказ.");
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Транзакция завершена. Начните новый заказ.");
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Транзакция завершена. Начните новый заказ.");
    }

    @Override
    public void endTrip(CarOrder order) {
        if (!order.isPaid()) {
            System.out.println("Оплата требуется для завершения транзакции.");
            order.pay();
        }
        System.out.println("Поездка завершена и оплачена. Готово к новому заказу.");
        order.setState(order.getIdleState()); // TripCompleted -> Idle
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Ошибка: Поездка уже завершена.");
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Поездка завершена (TripCompleted)] Ожидание оплаты.");
    }
}

class TripCancelledState implements CarOrderState {
    @Override
    public void selectCar(CarOrder order) {
        System.out.println("Заказ отменен. Начните новый заказ.");
        order.setState(order.getIdleState()); // TripCancelled -> Idle
        order.selectCar();
    }

    @Override
    public void confirmOrder(CarOrder order) {
        System.out.println("Действие невозможно: Заказ отменен.");
    }
    
    @Override
    public void carArrived(CarOrder order) {
        System.out.println("Действие невозможно: Заказ отменен.");
    }

    @Override
    public void startTrip(CarOrder order) {
        System.out.println("Действие невозможно: Заказ отменен.");
    }

    @Override
    public void endTrip(CarOrder order) {
        System.out.println("Действие невозможно: Заказ отменен.");
    }

    @Override
    public void cancelOrder(CarOrder order) {
        System.out.println("Действие невозможно: Заказ уже отменен.");
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Заказ отменен (TripCancelled)] Ожидание нового заказа.");
    }
}


public class Main {
    public static void main(String[] args) {
        
        System.out.println("\n*** СЦЕНАРИЙ 1: УСПЕШНАЯ ПОЕЗДКА ***");
        CarOrder order1 = new CarOrder("T-001");
        
        order1.selectCar();     // Idle -> CarSelected
        order1.confirmOrder();  // CarSelected -> OrderConfirmed
        order1.carArrived();    // OrderConfirmed -> CarArrived
        order1.startTrip();     // CarArrived -> InTrip
        order1.endTrip();       // InTrip -> TripCompleted (ожидание оплаты)
        order1.pay();           // Оплата
        order1.endTrip();       // TripCompleted -> Idle (завершение)

        System.out.println("\n*** СЦЕНАРИЙ 2: ОТМЕНА ЗАКАЗА ***");
        CarOrder order2 = new CarOrder("T-002");
        
        order2.selectCar();     // Idle -> CarSelected
        order2.confirmOrder();  // CarSelected -> OrderConfirmed
        order2.cancelOrder();   // OrderConfirmed -> TripCancelled
        
        order2.carArrived();
        order2.selectCar();     // TripCancelled -> Idle -> CarSelected
        
        System.out.println("\n*** СЦЕНАРИЙ 3: НЕВЕРНЫЙ ПОРЯДОК ДЕЙСТВИЙ ***");
        CarOrder order3 = new CarOrder("T-003");
        
        order3.confirmOrder();
        order3.carArrived();
        
        order3.selectCar();
        order3.startTrip();
    }
}

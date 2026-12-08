# طرح آموزش نوشتن JavaScript پروژه ShopBoard از صفر

این آموزش را می‌توانید به شکل یک جلسه‌ی طولانی یا چند جلسه‌ی کوتاه تدریس کنید. هدف این است که دانشجو بفهمد اطلاعات سفارش‌ها از کجا می‌آیند، چطور به صفحه نمایش داده می‌شوند و چطور با فرم، جست‌وجو، فیلتر، مرتب‌سازی و حذف تغییر می‌کنند.

## پیش‌نیاز: HTML آماده باشد

قبل از نوشتن JavaScript، در `index.html` این اجزا و شناسه‌ها باید وجود داشته باشند:

- جدول سفارش‌ها با `<tbody id="orders-list">`
- آمارها: `total-orders`، `total-sales` و `products-sold`
- فرم سفارش با شناسه‌ی `order-form`
- ورودی‌ها: `customer-input`، `product-select`، `quantity-input` و `amount-input`
- جست‌وجو: `search-input`
- فیلتر وضعیت: `status-filter`
- دکمه‌ی مرتب‌سازی: `sort-button`
- پیام فرم: `form-message`

JavaScript با استفاده از این شناسه‌ها، عناصر HTML را پیدا و کنترل می‌کند.

---

## مرحله ۱: تعریف داده‌های محصول و سفارش

اول ساختار اطلاعات را مشخص کنید. هر محصول شناسه، نام و قیمت دارد:

```js
const products = [
  { id: 1, name: "Wireless Headphones", price: 129.99 },
  { id: 2, name: "Running Shoes", price: 79.5 },
];
```

هر سفارش هم اطلاعات مشتری، محصول، مبلغ کل، وضعیت و تعداد را نگه می‌دارد:

```js
let orders = [
  {
    id: 1001,
    customer: "Alice Brown",
    productId: 1,
    amount: 129.99,
    status: "pending",
    quantity: 1,
  },
];
```

**توضیح برای دانشجو:**

- از `const` برای آرایه‌ی محصولات استفاده می‌کنیم چون خود متغیر `products` را دوباره مقداردهی نمی‌کنیم.
- از `let` برای `orders` استفاده می‌کنیم چون سفارش‌ها در طول اجرای برنامه اضافه یا حذف می‌شوند.
- `productId` به محصول اشاره می‌کند. برای پیدا کردن نام یا قیمت محصول، بعداً آن را در آرایه‌ی `products` جست‌وجو می‌کنیم.
- `amount` مبلغ کل سفارش است؛ یعنی قیمت هر واحد ضرب‌در تعداد.

---

## مرحله ۲: وصل کردن JavaScript به HTML

با `querySelector` عناصر صفحه را پیدا می‌کنیم:

```js
const ordersList = document.querySelector("#orders-list");
const totalOrders = document.querySelector("#total-orders");
const totalSales = document.querySelector("#total-sales");

const orderForm = document.querySelector("#order-form");
const customerInput = document.querySelector("#customer-input");
const productSelect = document.querySelector("#product-select");
const quantityInput = document.querySelector("#quantity-input");
const amountInput = document.querySelector("#amount-input");

const searchInput = document.querySelector("#search-input");
const statusFilter = document.querySelector("#status-filter");
const sortButton = document.querySelector("#sort-button");
```

**توضیح متد:**  
`document.querySelector()` اولین عنصری را پیدا می‌کند که با selector داده‌شده مطابقت دارد. `#orders-list` یعنی عنصری که `id="orders-list"` دارد.

---

## مرحله ۳: ساخت توابع کمکی

### پیدا کردن محصول

```js
const getProduct = (productId) => products.find((product) => product.id === productId);
```

**توضیح متد:**  
`find()` اولین عضو آرایه را پیدا می‌کند که شرط داخل آن درست باشد. اینجا محصولی را برمی‌گرداند که شناسه‌اش با `productId` برابر است.

---

## مرحله ۴: پر کردن فهرست محصولات در فرم

```js
const renderProductOptions = function () {
  const options = products.map(
    (product) => `<option value="${product.id}">${product.name}</option>`,
  );

  productSelect.insertAdjacentHTML("beforeend", options.join(""));
};
```

**توضیح متدها:**

- `map()` هر محصول را به یک رشته‌ی `<option>` تبدیل می‌کند و آرایه‌ی جدیدی می‌سازد.
- `join("")` اعضای آرایه را به یک رشته‌ی واحد می‌چسباند.
- `insertAdjacentHTML()` رشته‌ی HTML را به صفحه اضافه می‌کند.
- مقدار `value` همان شناسه‌ی محصول است؛ متن قابل‌مشاهده، نام محصول است.

---

## مرحله ۵: محاسبه و نمایش آمار

```js
const updateSummary = function () {
  const sales = orders.reduce((total, order) => total + order.amount, 0);

  const sold = orders.reduce((total, order) => total + order.quantity, 0);

  totalOrders.textContent = orders.length;
  totalSales.textContent = `$${sales}`;
  productsSold.textContent = sold;
};
```

**توضیح متد و ویژگی‌ها:**

- `reduce()` اعضای آرایه را به یک مقدار نهایی تبدیل می‌کند؛ اینجا مبلغ کل یا تعداد کالاها را جمع می‌زند.
- عدد `0` مقدار اولیه‌ی جمع است.
- `orders.length` تعداد سفارش‌هاست.
- `textContent` متن داخل یک عنصر HTML را تغییر می‌دهد. در این نسخه، `$` با یک template literal به ابتدای مبلغ اضافه می‌شود؛ برای مثال `129.99` به شکل `$129.99` نمایش داده می‌شود.

تأکید کنید: تعداد سفارش‌ها با تعداد کالاهای فروخته‌شده یکی نیست. اگر یک سفارش شامل دو کالا باشد، یک سفارش داریم ولی دو کالا فروخته شده است.

---

## مرحله ۶: نمایش سفارش‌ها در جدول

```js
const renderOrders = function (ordersToRender) {
  ordersList.innerHTML = "";

  ordersToRender.forEach((order) => {
    const product = getProduct(order.productId);

    const row = `
      <tr>
        <td>#${order.id}</td>
        <td>${order.customer}</td>
        <td>${product.name}</td>
        <td>${order.quantity}</td>
        <td>$${order.amount}</td>
        <td>${order.status}</td>
        <td>
          <button class="delete-button" data-id="${order.id}">
            Delete
          </button>
        </td>
      </tr>
    `;

    ordersList.insertAdjacentHTML("beforeend", row);
  });
};
```

**توضیح متدها و ویژگی‌ها:**

- `innerHTML = ""` محتوای قبلی جدول را پاک می‌کند تا ردیف‌ها دوباره ساخته شوند.
- `forEach()` برای هر سفارش یک بار کد داخل تابع را اجرا می‌کند.
- `getProduct()` نام محصول را با استفاده از شناسه‌اش پیدا می‌کند.
- `data-id` شناسه‌ی سفارش را روی دکمه نگه می‌دارد تا هنگام حذف بدانیم کدام سفارش انتخاب شده است.

در نسخه‌ی کامل، اگر فهرست خالی باشد، می‌توان پیام «سفارشی پیدا نشد» را هم نمایش داد.

---

## مرحله ۷: اضافه کردن سفارش از فرم

```js
orderForm.addEventListener("submit", function (event) {
  event.preventDefault();

  const customer = customerInput.value.trim();
  const productId = Number(productSelect.value);
  const quantity = Number(quantityInput.value);
  const selectedProduct = getProduct(productId);

  const enteredPrice = amountInput.value.trim();
  const unitPrice = enteredPrice === "" ? selectedProduct?.price : Number(enteredPrice);

  if (
    !customer ||
    !selectedProduct ||
    !Number.isInteger(quantity) ||
    quantity < 1 ||
    !Number.isFinite(unitPrice) ||
    unitPrice <= 0
  ) {
    formMessage.textContent = "Please complete all fields with valid values.";
    return;
  }

  const newOrder = {
    id: orders.length ? Math.max(...orders.map((order) => order.id)) + 1 : 1001,
    customer,
    productId,
    quantity,
    amount: unitPrice * quantity,
    status: "pending",
  };

  orders.unshift(newOrder);
  orderForm.reset();
  quantityInput.value = 1;

  updateUI();
});
```

**توضیح بخش‌های مهم:**

- `addEventListener("submit", ...)` تابع را هنگام ارسال فرم اجرا می‌کند.
- `event.preventDefault()` جلوی بارگذاری دوباره‌ی صفحه را می‌گیرد.
- `.value` مقدار ورودی را می‌خواند.
- `.trim()` فاصله‌های ابتدا و انتهای نام را حذف می‌کند.
- `Number()` متن ورودی را به عدد تبدیل می‌کند.
- اگر مبلغ خالی باشد، از قیمت پیش‌فرض محصول استفاده می‌شود.
- `Number.isInteger()` بررسی می‌کند تعداد عدد صحیح باشد.
- `Number.isFinite()` بررسی می‌کند مبلغ یک عدد معتبر و محدود باشد.
- `Math.max(...orders.map(...))` بزرگ‌ترین شناسه‌ی فعلی را پیدا می‌کند تا شناسه‌ی سفارش جدید تکراری نشود.
- `unshift()` سفارش را ابتدای آرایه اضافه می‌کند.
- `reset()` ورودی‌های فرم را پاک می‌کند.

با `quantityInput.value = 1` مقدار تعداد را پس از پاک شدن فرم دوباره روی ۱ می‌گذاریم.

---

## مرحله ۸: جست‌وجو و فیلتر سفارش‌ها

برای اینکه جست‌وجو و فیلتر هر دو روی سفارش‌ها اعمال شوند، یک تابع می‌سازیم:

```js
const updateOrdersView = function () {
  const searchTerm = searchInput.value.toLowerCase().trim();
  const selectedStatus = statusFilter.value;

  const visibleOrders = orders.filter((order) => {
    const product = getProduct(order.productId);

    const matchesSearch =
      order.customer.toLowerCase().includes(searchTerm) ||
      product.name.toLowerCase().includes(searchTerm) ||
      String(order.id).includes(searchTerm);

    const matchesStatus = selectedStatus === "all" || order.status === selectedStatus;

    return matchesSearch && matchesStatus;
  });

  renderOrders(visibleOrders);
};
```

**توضیح متدها:**

- `toLowerCase()` حروف را کوچک می‌کند تا جست‌وجو به بزرگ یا کوچک بودن حروف حساس نباشد.
- `includes()` بررسی می‌کند آیا متن مورد جست‌وجو در یک رشته وجود دارد.
- `String(order.id)` شناسه‌ی عددی را به متن تبدیل می‌کند تا قابل جست‌وجو باشد.
- `filter()` آرایه‌ی جدیدی می‌سازد که فقط سفارش‌های مطابق شرط را دارد.
- `&&` می‌گوید سفارش باید هم با عبارت جست‌وجو و هم با وضعیت انتخابی مطابقت داشته باشد.
- `||` می‌گوید اگر «همه‌ی وضعیت‌ها» انتخاب شده یا وضعیت سفارش مطابق باشد، شرط وضعیت قبول است.

---

## مرحله ۹: مرتب‌سازی مبلغ‌ها

متغیری برای نگه داشتن جهت مرتب‌سازی تعریف کنید:

```js
let isSortedAscending = false;
```

داخل تابع نمایش، قبل از `renderOrders` مرتب‌سازی را اعمال کنید:

```js
if (isSortedAscending) {
  visibleOrders.sort((a, b) => a.amount - b.amount);
}
```

و برای دکمه:

```js
sortButton.addEventListener("click", function () {
  isSortedAscending = !isSortedAscending;
  updateOrdersView();
});
```

**توضیح:**

- `!` مقدار بولی را برعکس می‌کند؛ `true` را `false` و برعکس.
- `sort()` آرایه را مرتب می‌کند.
- `a.amount - b.amount` ترتیب صعودی مبلغ‌ها را می‌سازد.
- چون `filter()` آرایه‌ی تازه‌ای برمی‌گرداند، مرتب‌سازی اینجا آرایه‌ی اصلی `orders` را تغییر نمی‌دهد.

---

## مرحله ۱۰: حذف سفارش با Event Delegation

دکمه‌های حذف در زمان اجرا داخل جدول ساخته می‌شوند. بنابراین به‌جای وصل کردن رویداد جداگانه به تک‌تک دکمه‌ها، رویداد را روی جدول می‌گذاریم:

```js
ordersList.addEventListener("click", function (event) {
  const deleteButton = event.target.closest(".delete-button");
  if (!deleteButton) return;

  const orderId = Number(deleteButton.dataset.id);

  orders = orders.filter((order) => order.id !== orderId);

  updateUI();
});
```

**توضیح متدها و ویژگی‌ها:**

- `event.target` عنصری است که کاربر روی آن کلیک کرده است.
- `closest()` نزدیک‌ترین عنصر مطابق selector را از خود عنصر یا والدهایش پیدا می‌کند. این کار کمک می‌کند اگر کاربر روی آیکون داخل دکمه کلیک کرد هم دکمه پیدا شود.
- `dataset.id` مقدار `data-id` دکمه را می‌خواند.
- `filter()` سفارش حذف‌شده را کنار می‌گذارد و آرایه‌ی جدید می‌سازد.

---

## مرحله ۱۱: تابع هماهنگ‌کننده و شروع برنامه

```js
const updateUI = function () {
  updateSummary();
  updateOrdersView();
};

searchInput.addEventListener("input", updateOrdersView);
statusFilter.addEventListener("change", updateOrdersView);

renderProductOptions();
updateUI();
```

**توضیح:**

- تابع `updateUI()` آمار و جدول را با داده‌های فعلی هماهنگ می‌کند.
- رویداد `input` با هر تغییر متن جست‌وجو اجرا می‌شود.
- رویداد `change` با تغییر وضعیت انتخابی اجرا می‌شود.
- در پایان، گزینه‌های محصول ساخته می‌شوند و اولین نمایش صفحه انجام می‌گیرد.

## جمع‌بندی برای پایان درس

از دانشجو بخواهید مسیر یک سفارش را با صدای بلند توضیح دهد:

1. فرم را پر می‌کند و submit می‌شود.
2. JavaScript جلوی reload صفحه را می‌گیرد و ورودی‌ها را می‌خواند.
3. محصول انتخابی را پیدا می‌کند.
4. قیمت واحد را از ورودی یا قیمت پیش‌فرض محصول می‌گیرد.
5. سفارش جدید را به آرایه اضافه می‌کند.
6. آمار و جدول دوباره از روی آرایه ساخته می‌شوند.

نکته‌ی اصلی طراحی این پروژه این است که آرایه‌ی `orders` منبع اصلی داده‌هاست؛ جدول و آمار از روی آن ساخته می‌شوند.

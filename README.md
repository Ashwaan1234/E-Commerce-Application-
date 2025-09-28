// models/product.dart
class Product {
  final String id;
  final String title;
  final String description;
  final double price;
  final List<String> images;
  Product({required this.id, required this.title, required this.description, required this.price, required this.images});
  factory Product.fromJson(Map<String, dynamic> j) => Product(
    id: j['id'],
    title: j['title'],
    description: j['description'],
    price: (j['price'] as num).toDouble(),
    images: List<String>.from(j['images'] ?? []),
  );
}
// services/api.dart (simplified)
import 'dart:convert';
import 'package:http/http.dart' as http;
class Api {
  final String base = 'https://api.yourdomain.com/v1';
  Future<List<Product>> fetchProducts({int limit = 20, String? cursor}) async {
    final uri = Uri.parse('$base/products?limit=$limit${cursor!=null? '&cursor=$cursor':''}');
    final res = await http.get(uri, headers: {'Authorization': 'Bearer YOUR_TOKEN'});
    if (res.statusCode==200) {
      final data = jsonDecode(res.body);
      return (data['items'] as List).map((e)=>Product.fromJson(e)).toList();
    }
    throw Exception('Failed to load');
  }
}
await Stripe.instance.initPaymentSheet(paymentSheetParameters: PaymentSheetParameters(
  paymentIntentClientSecret: clientSecret,
  merchantDisplayName: 'Your Shop',
));
// then present:
await Stripe.instance.presentPaymentSheet();

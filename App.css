import React, { useState } from "react";
import "./App.css"; // create this CSS file for styling

function App() {
  const [selectedProduct, setSelectedProduct] = useState(null);

  const products = [
    {
      id: 1,
      name: "KL University Hoodie",
      price: "₹999",
      shortDesc: "Comfortable cotton hoodie with KLU logo",
      fullDesc:
        "Stay warm and stylish with this high-quality KL University hoodie made from soft cotton blend. Perfect for everyday wear on campus.",
      image: "https://via.placeholder.com/300x200?text=KLU+Hoodie",
    },
    {
      id: 2,
      name: "KLU Coffee Mug",
      price: "₹299",
      shortDesc: "Ceramic mug with KLU emblem",
      fullDesc:
        "Enjoy your favorite beverages in this durable KLU ceramic mug featuring the official university emblem. Dishwasher safe.",
      image: "https://via.placeholder.com/300x200?text=KLU+Mug",
    },
    {
      id: 3,
      name: "KLU Notebook",
      price: "₹149",
      shortDesc: "Stylish notebook with university branding",
      fullDesc:
        "Take notes in style with this spiral-bound KLU notebook. Comes with 200 ruled pages and a sleek matte cover.",
      image: "https://via.placeholder.com/300x200?text=KLU+Notebook",
    },
  ];

  return (
    <div className="app-container">
      <h1>KL University Online Store</h1>
      <div className="product-list">
        {products.map((product) => (
          <div
            className="product-card"
            key={product.id}
            onClick={() => setSelectedProduct(product)}
          >
            <h3>{product.name}</h3>
            <p className="price">{product.price}</p>
            <p>{product.shortDesc}</p>
          </div>
        ))}
      </div>

      {/* Pop-up Modal */}
      {selectedProduct && (
        <div className="popup-overlay">
          <div className="popup">
            <button className="close-btn" onClick={() => setSelectedProduct(null)}>
              ✖
            </button>
            <img src={selectedProduct.image} alt={selectedProduct.name} />
            <h2>{selectedProduct.name}</h2>
            <p className="price">{selectedProduct.price}</p>
            <p>{selectedProduct.fullDesc}</p>
          </div>
        </div>
      )}
    </div>
  );
}

export default App;
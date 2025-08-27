from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List, Optional

# Create FastAPI app instance
app = FastAPI()

# Data model using Pydantic
class Item(BaseModel):
    id: int
    name: str
    description: Optional[str] = None
    price: float

class ItemCreate(BaseModel):
    name: str
    description: Optional[str] = None
    price: float

class ItemUpdate(BaseModel):
    name: Optional[str] = None
    description: Optional[str] = None
    price: Optional[float] = None

# In-memory database (in real apps, use a proper database)
items_db = [
    {"id": 1, "name": "Laptop", "description": "Gaming laptop", "price": 999.99},
    {"id": 2, "name": "Mouse", "description": "Wireless mouse", "price": 29.99}
]

# GET - Retrieve all items
@app.get("/items", response_model=List[Item])
def get_all_items():
    """Get all items from the database"""
    return items_db

# GET - Retrieve a specific item by ID
@app.get("/items/{item_id}", response_model=Item)
def get_item(item_id: int):
    """Get a single item by its ID"""
    for item in items_db:
        if item["id"] == item_id:
            return item
    raise HTTPException(status_code=404, detail="Item not found")

# POST - Create a new item
@app.post("/items", response_model=Item)
def create_item(item: ItemCreate):
    """Create a new item"""
    # Generate new ID (in real apps, database handles this)
    new_id = max(item["id"] for item in items_db) + 1 if items_db else 1
    
    new_item = {
        "id": new_id,
        "name": item.name,
        "description": item.description,
        "price": item.price
    }
    items_db.append(new_item)
    return new_item

# PUT - Update an entire item
@app.put("/items/{item_id}", response_model=Item)
def update_item(item_id: int, item: ItemCreate):
    """Update an entire item (replace all fields)"""
    for i, existing_item in enumerate(items_db):
        if existing_item["id"] == item_id:
            updated_item = {
                "id": item_id,
                "name": item.name,
                "description": item.description,
                "price": item.price
            }
            items_db[i] = updated_item
            return updated_item
    raise HTTPException(status_code=404, detail="Item not found")

# PATCH - Partially update an item
@app.patch("/items/{item_id}", response_model=Item)
def patch_item(item_id: int, item: ItemUpdate):
    """Partially update an item (update only provided fields)"""
    for i, existing_item in enumerate(items_db):
        if existing_item["id"] == item_id:
            # Update only fields that were provided
            if item.name is not None:
                existing_item["name"] = item.name
            if item.description is not None:
                existing_item["description"] = item.description
            if item.price is not None:
                existing_item["price"] = item.price
            
            items_db[i] = existing_item
            return existing_item
    raise HTTPException(status_code=404, detail="Item not found")

# DELETE - Remove an item
@app.delete("/items/{item_id}")
def delete_item(item_id: int):
    """Delete an item by its ID"""
    for i, item in enumerate(items_db):
        if item["id"] == item_id:
            deleted_item = items_db.pop(i)
            return {"message": f"Item {item_id} deleted successfully"}
    raise HTTPException(status_code=404, detail="Item not found")

# Root endpoint
@app.get("/")
def read_root():
    return {"message": "Welcome to FastAPI CRUD example!"}

# To run the server:
# pip install fastapi uvicorn
# uvicorn main:app --reload
# Then visit: http://127.0.0.1:8000/docs for interactive API documentation


Sitelink:https://sites.google.com/view/theschoolofautomation/agentic-ai/fast-api

# Wash-It
import React, { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";

export default function LaundryPlatform() {
  const [customers, setCustomers] = useState([]);
  const [orders, setOrders] = useState([]);
  const [name, setName] = useState("");

  const generateRef = () => `LND-${Date.now()}`;

  const addCustomer = () => {
    const ref = generateRef();
    setCustomers([...customers, { name, ref }]);
    setName("");
  };

  const createOrder = (customer) => {
    setOrders([...orders, { customer, status: "Received" }]);
  };

  return (
    <div className="p-6 grid gap-6">
      <h1 className="text-3xl font-bold">Laundry Management Platform</h1>

      <Tabs defaultValue="pos">
        <TabsList>
          <TabsTrigger value="pos">POS</TabsTrigger>
          <TabsTrigger value="customers">Customers</TabsTrigger>
          <TabsTrigger value="orders">Orders</TabsTrigger>
          <TabsTrigger value="drivers">Drivers & Routes</TabsTrigger>
          <TabsTrigger value="marketing">Marketing</TabsTrigger>
        </TabsList>

        <TabsContent value="pos">
          <Card className="mt-4">
            <CardContent className="grid gap-4">
              <h2 className="text-xl font-semibold">Point of Sale</h2>
              <p>Accept payments, generate receipts, and link orders to customer reference numbers.</p>
              <Button>Process Payment</Button>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="customers">
          <Card className="mt-4">
            <CardContent className="grid gap-4">
              <h2 className="text-xl font-semibold">Customers</h2>
              <div className="flex gap-2">
                <Input placeholder="Customer Name" value={name} onChange={(e) => setName(e.target.value)} />
                <Button onClick={addCustomer}>Add</Button>
              </div>
              <ul className="text-sm">
                {customers.map((c, i) => (
                  <li key={i} className="flex justify-between">
                    {c.name} – Ref: {c.ref}
                    <Button size="sm" onClick={() => createOrder(c)}>Create Order</Button>
                  </li>
                ))}
              </ul>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="orders">
          <Card className="mt-4">
            <CardContent className="grid gap-4">
              <h2 className="text-xl font-semibold">Laundry Tracking</h2>
              <ul className="text-sm">
                {orders.map((o, i) => (
                  <li key={i}>
                    {o.customer.name} ({o.customer.ref}) – Status: {o.status}
                  </li>
                ))}
              </ul>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="drivers">
          <Card className="mt-4">
            <CardContent className="grid gap-4">
              <h2 className="text-xl font-semibold">Driver App & Route Planning</h2>
              <p>Assign pickups/deliveries, optimize routes, and track driver progress.</p>
              <Button>Generate Routes</Button>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="marketing">
          <Card className="mt-4">
            <CardContent className="grid gap-4">
              <h2 className="text-xl font-semibold">Marketing & SMS</h2>
              <p>Send SMS notifications and promotions to customers.</p>
              <Button>Send SMS</Button>
            </CardContent>
          </Card>
        </TabsContent>
      </Tabs>
    </div>
  );
}

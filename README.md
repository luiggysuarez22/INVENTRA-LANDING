import React from "react";
import { motion } from "framer-motion";
import { Search, Building2, Database, MessageCircle, ArrowRight, CheckCircle2, Network, BarChart3, UploadCloud, MapPin } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

const categories = [
  "Llantas",
  "Rines",
  "Material eléctrico",
  "Iluminación automotriz",
  "Autopartes",
  "Accesorios"
];

const benefits = [
  "Más visibilidad digital para tu inventario",
  "Más oportunidades comerciales sin cambiar tu operación",
  "Clientes que buscan productos específicos",
  "Cotizaciones más rápidas y organizadas",
  "Presencia dentro de una red comercial regional",
  "Carga inicial simple por Excel, catálogo o WhatsApp"
];

const steps = [
  {
    icon: Building2,
    title: "Empresas se vinculan",
    text: "Aliados comerciales comparten su catálogo, referencias o inventario disponible."
  },
  {
    icon: Database,
    title: "Inventra organiza la información",
    text: "Estructuramos productos, categorías, referencias y disponibilidad para facilitar la búsqueda."
  },
  {
    icon: Search,
    title: "Clientes buscan inventario",
    text: "Usuarios encuentran productos por referencia, medida, marca, categoría o necesidad."
  },
  {
    icon: MessageCircle,
    title: "Se generan cotizaciones",
    text: "Conectamos la demanda con el proveedor adecuado para cerrar oportunidades comerciales."
  }
];

export default function InventraLandingPage() {
  return (
    <div className="min-h-screen bg-[#050A12] text-white overflow-hidden">
      <div className="absolute inset-0 bg-[radial-gradient(circle_at_20%_10%,rgba(0,178,255,0.22),transparent_28%),radial-gradient(circle_at_80%_20%,rgba(0,119,255,0.18),transparent_30%)]" />
      <div className="relative z-10">
        <header className="max-w-7xl mx-auto px-6 py-6 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-400 to-blue-600 flex items-center justify-center shadow-lg shadow-blue-500/20">
              <Network className="w-6 h-6 text-white" />
            </div>
            <div>
              <p className="text-2xl font-semibold tracking-[0.22em] leading-none">INVENTRA</p>
              <p className="text-[10px] tracking-[0.26em] text-slate-300 mt-1">CONECTAMOS INVENTARIO Y DEMANDA</p>
            </div>
          </div>
          <Button className="hidden md:flex bg-white text-[#050A12] hover:bg-slate-200 rounded-full px-6">
            Quiero ser aliado
          </Button>
        </header>

        <main>
          <section className="max-w-7xl mx-auto px-6 pt-16 pb-24 grid lg:grid-cols-2 gap-14 items-center">
            <motion.div initial={{ opacity: 0, y: 25 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}>
              <div className="inline-flex items-center gap-2 rounded-full border border-blue-400/30 bg-blue-400/10 px-4 py-2 text-sm text-blue-100 mb-6">
                <MapPin className="w-4 h-4" />
                Red inteligente de inventarios del Caribe
              </div>
              <h1 className="text-5xl md:text-7xl font-semibold leading-[0.95] tracking-tight">
                Encuentra inventario. <span className="text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 to-blue-500">Conecta demanda.</span>
              </h1>
              <p className="text-lg md:text-xl text-slate-300 mt-6 max-w-xl leading-relaxed">
                INVENTRA centraliza inventarios de proveedores, distribuidores y comercios para que clientes y empresas encuentren productos más rápido, coticen mejor y vendan más.
              </p>
              <div className="mt-8 flex flex-col sm:flex-row gap-4">
                <Button className="bg-blue-600 hover:bg-blue-500 rounded-full px-7 py-6 text-base">
                  Buscar inventario <ArrowRight className="ml-2 w-5 h-5" />
                </Button>
                <Button variant="outline" className="border-white/20 bg-white/5 hover:bg-white/10 rounded-full px-7 py-6 text-base text-white">
                  Vincular mi empresa
                </Button>
              </div>
              <p className="text-sm text-slate-400 mt-5">MVP inicial: Barranquilla · Atlántico · Caribe colombiano</p>
            </motion.div>

            <motion.div initial={{ opacity: 0, scale: 0.96 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.7, delay: 0.1 }}>
              <Card className="bg-white/8 border-white/10 backdrop-blur-xl rounded-[2rem] shadow-2xl shadow-blue-900/30">
                <CardContent className="p-6 md:p-8">
                  <div className="bg-[#07111F] border border-white/10 rounded-[1.5rem] p-5">
                    <p className="text-sm text-slate-400 mb-3">¿Qué estás buscando?</p>
                    <div className="flex items-center gap-3 bg-white rounded-2xl px-5 py-4 text-[#050A12]">
                      <Search className="w-5 h-5 text-blue-600" />
                      <span className="text-base md:text-lg font-medium">Ej: 205/55R16, breaker 20A, cable 12 AWG…</span>
                    </div>
                    <div className="grid grid-cols-2 gap-3 mt-5">
                      {categories.map((item) => (
                        <div key={item} className="rounded-2xl bg-white/5 border border-white/10 px-4 py-3 text-sm text-slate-200">
                          {item}
                        </div>
                      ))}
                    </div>
                  </div>
                  <div className="grid grid-cols-3 gap-3 mt-4">
                    <div className="rounded-2xl bg-blue-600/20 border border-blue-400/20 p-4">
                      <p className="text-2xl font-semibold">10+</p>
                      <p className="text-xs text-slate-300">aliados iniciales</p>
                    </div>
                    <div className="rounded-2xl bg-cyan-500/15 border border-cyan-400/20 p-4">
                      <p className="text-2xl font-semibold">1K+</p>
                      <p className="text-xs text-slate-300">productos meta</p>
                    </div>
                    <div className="rounded-2xl bg-white/5 border border-white/10 p-4">
                      <p className="text-2xl font-semibold">B2B</p>
                      <p className="text-xs text-slate-300">red comercial</p>
                    </div>
                  </div>
                </CardContent>
              </Card>
            </motion.div>
          </section>

          <section className="bg-white text-[#06101D] py-24">
            <div className="max-w-7xl mx-auto px-6">
              <div className="max-w-3xl">
                <p className="text-blue-600 font-semibold tracking-[0.18em] text-sm uppercase">El problema</p>
                <h2 className="text-4xl md:text-5xl font-semibold mt-4">Mucho inventario existe, pero no está bien conectado con la demanda.</h2>
                <p className="text-slate-600 text-lg mt-5 leading-relaxed">
                  Hoy muchas empresas venden por WhatsApp, catálogos PDF, Excel o redes sociales. El resultado: clientes que no encuentran rápido lo que necesitan y proveedores que pierden oportunidades comerciales.
                </p>
              </div>

              <div className="grid md:grid-cols-3 gap-5 mt-12">
                {["Inventarios difíciles de encontrar", "Cotizaciones lentas y dispersas", "Poca visibilidad digital especializada"].map((item) => (
                  <Card key={item} className="rounded-3xl border-slate-200 shadow-sm">
                    <CardContent className="p-7">
                      <CheckCircle2 className="w-7 h-7 text-blue-600 mb-5" />
                      <p className="text-xl font-semibold">{item}</p>
                    </CardContent>
                  </Card>
                ))}
              </div>
            </div>
          </section>

          <section className="py-24">
            <div className="max-w-7xl mx-auto px-6">
              <div className="grid lg:grid-cols-2 gap-12 items-start">
                <div>
                  <p className="text-cyan-300 font-semibold tracking-[0.18em] text-sm uppercase">Cómo funciona</p>
                  <h2 className="text-4xl md:text-5xl font-semibold mt-4">Una red comercial simple, organizada y escalable.</h2>
                  <p className="text-slate-300 text-lg mt-5 leading-relaxed">
                    INVENTRA empieza conectando proveedores y clientes a través de inventarios organizados, cotizaciones rápidas y comunicación directa.
                  </p>
                </div>
                <div className="grid gap-4">
                  {steps.map((step, index) => {
                    const Icon = step.icon;
                    return (
                      <Card key={step.title} className="bg-white/7 border-white/10 rounded-3xl">
                        <CardContent className="p-6 flex gap-5">
                          <div className="w-12 h-12 rounded-2xl bg-blue-600 flex items-center justify-center shrink-0">
                            <Icon className="w-6 h-6 text-white" />
                          </div>
                          <div>
                            <p className="text-sm text-blue-200 mb-1">Paso {index + 1}</p>
                            <h3 className="text-xl font-semibold text-white">{step.title}</h3>
                            <p className="text-slate-300 mt-2">{step.text}</p>
                          </div>
                        </CardContent>
                      </Card>
                    );
                  })}
                </div>
              </div>
            </div>
          </section>

          <section className="bg-[#07111F] py-24 border-y border-white/10">
            <div className="max-w-7xl mx-auto px-6">
              <div className="text-center max-w-3xl mx-auto">
                <p className="text-cyan-300 font-semibold tracking-[0.18em] text-sm uppercase">Para empresas aliadas</p>
                <h2 className="text-4xl md:text-5xl font-semibold mt-4">Más visibilidad para mover más inventario.</h2>
              </div>
              <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-5 mt-12">
                {benefits.map((item) => (
                  <div key={item} className="rounded-3xl bg-white/6 border border-white/10 p-6 flex gap-4 items-start">
                    <CheckCircle2 className="w-6 h-6 text-cyan-300 shrink-0 mt-1" />
                    <p className="text-slate-100 text-lg">{item}</p>
                  </div>
                ))}
              </div>
            </div>
          </section>

          <section className="py-24">
            <div className="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-12 items-center">
              <div>
                <p className="text-cyan-300 font-semibold tracking-[0.18em] text-sm uppercase">Visión futura</p>
                <h2 className="text-4xl md:text-5xl font-semibold mt-4">De buscador de inventarios a infraestructura comercial.</h2>
                <p className="text-slate-300 text-lg mt-5 leading-relaxed">
                  INVENTRA nace como una red de búsqueda y cotización, pero está diseñada para evolucionar hacia abastecimiento B2B, inteligencia de datos, integraciones y logística.
                </p>
              </div>
              <div className="grid gap-4">
                <Card className="bg-white/7 border-white/10 rounded-3xl">
                  <CardContent className="p-7 flex gap-5">
                    <UploadCloud className="w-8 h-8 text-cyan-300" />
                    <div>
                      <h3 className="text-xl font-semibold text-white">Carga híbrida de inventario</h3>
                      <p className="text-slate-300 mt-2">Excel, CSV, catálogos, WhatsApp e integraciones futuras.</p>
                    </div>
                  </CardContent>
                </Card>
                <Card className="bg-white/7 border-white/10 rounded-3xl">
                  <CardContent className="p-7 flex gap-5">
                    <BarChart3 className="w-8 h-8 text-blue-300" />
                    <div>
                      <h3 className="text-xl font-semibold text-white">Datos comerciales accionables</h3>
                      <p className="text-slate-300 mt-2">Qué se busca, qué rota, qué escasea y dónde hay oportunidades.</p>
                    </div>
                  </CardContent>
                </Card>
              </div>
            </div>
          </section>

          <section className="px-6 pb-24">
            <div className="max-w-7xl mx-auto rounded-[2.5rem] bg-gradient-to-br from-blue-600 to-cyan-500 p-8 md:p-14 text-center shadow-2xl shadow-blue-900/40">
              <h2 className="text-4xl md:text-5xl font-semibold">Estamos vinculando aliados estratégicos.</h2>
              <p className="text-blue-50 text-lg mt-5 max-w-2xl mx-auto">
                Si tu empresa tiene inventario, catálogo o productos disponibles, INVENTRA puede ayudarte a generar más visibilidad y nuevas oportunidades comerciales.
              </p>
              <div className="mt-8 flex flex-col sm:flex-row gap-4 justify-center">
                <Button className="bg-white text-blue-700 hover:bg-slate-100 rounded-full px-8 py-6 text-base">
                  Quiero vincular mi empresa
                </Button>
                <Button variant="outline" className="border-white/40 bg-white/10 hover:bg-white/20 text-white rounded-full px-8 py-6 text-base">
                  Hablar por WhatsApp
                </Button>
              </div>
            </div>
          </section>
        </main>
      </div>
    </div>
  );
}

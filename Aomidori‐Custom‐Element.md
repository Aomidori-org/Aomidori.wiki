# How to define an Aomidori element
You must tell Aomidori what rendering strategies your element supports.

This is a high-level overview of how you create an Aomidori element (this should be exported by default)

```ts
createAomidoriElement(el: AomidoriCustomElement, options: ComponentOptions)

class AomidoriCustomElement {
  
  protected isLoading;  //Defines if the component is still loading

  prerender(props) //Called if pre-rendering
  render(props)    //Called when re-rendering (+rendering for the first time if CSR)
  rehydrate(props) //Called when re-hydrating
}

interface ComponentOptions {
  renderingStratergy: "SSR" | "CSR" //Defines the rendering strategy. Basically if the component supports pre-rendering
}

```
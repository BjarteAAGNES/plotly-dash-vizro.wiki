# Python: plotly, dash, vizro, in a nutshell

* [**Plotly**](https://plotly.com/python/) *interactive charts*, wrapper around plotly.js (build on [D3.js](https://d3js.org/what-is-d3), [WebGL](https://www.khronos.org/webgl/))
* [**Dash**](https://dash.plotly.com/) *low code web application framework* (abstraction around [HTML](https://www.w3schools.com/html/), [CSS](https://www.w3schools.com/css/default.asp), and JavaScript ([React](https://www.w3schools.com/react/default.asp)))
* [**Vizro**](https://vizro.readthedocs.io/en/stable/) *high-level framework* built on top of Dash

## running apps without installing and deployment

### run example apps on HEROKU

* <https://dash-example-index.herokuapp.com/builtin-colorscales>

### run apps in browser using WebAssembly

NB: First time loading takes several seconds.  

* <https://wasmdash.vercel.app>  
* <https://py.cafe/vizro-official/vizro-iris-analysis>

### for JavaScript developers: react-plotly.js

* <https://codepen.io/rsreusser/pen/qPgwwJ?editors=1010>
* <https://plotly.com/javascript/plotly-fundamentals/>

## **Dash** material

* [Dash in 20 Minutes](https://dash.plotly.com/tutorial)

### online course (6 sessions)

* Covering: Layout, callbacks, interactive plots, and more.
* <https://maven.com/plotly/web-apps>
* lectures published on youtube [Building Data Apps in Python - Plotly Dash](https://www.youtube.com/playlist?list=PLYD54mj9I2JevdabetHsJ3RLCeMyBNKYV)
* fast track: session 2/3/4

### some dash components

* [dash.html](https://dash.plotly.com/dash-html-components)
* [dash.dcc](https://dash.plotly.com/dash-core-components) (*interactive components* using JavaScript, HTML, and CSS through React.js)
* [dash bootstrap](https://github.com/facultyai/dash-bootstrap-components) (layout styling)
* [dash Mantine](https://www.dash-mantine-components.com/) (grid layout structure)
* [dash AG Grid](https://dash.plotly.com/dash-ag-grid/) (data grid)  

## **plotly**

* [plotly.express](https://plotly.com/python-api-reference/plotly.express.html) *high-level interface* for data visualizations.
* [plotly.graph_objects](https://plotly.com/python-api-reference/plotly.graph_objects.html) *low-level interface* to figures, traces and layout
* [plotly visual themes](<https://plotly.com/python/templates/>)

## plotly.py 6.0 RC full native support for [Pandas](https://pandas.pydata.org/), [Polars](https://pola.rs/), and [PyArrow](https://arrow.apache.org/docs/python/index.html)

* <https://plotly.com/blog/chart-smarter-not-harder-universal-dataframe-support/>
* <https://github.com/plotly/plotly.py/blob/master/doc/python/px-arguments.md#input-data-as-non-pandas-dataframes>

## **vizro** a **high-level** framework built on top of Dash

* *Configuration approach with in-built best practices*, and the potential for customization and scalability through Dash.
* <https://vizro.readthedocs.io/en/stable/pages/explanation/faq/#why-should-i-use-vizro>
* example app: <https://py.cafe/vizro-official/vizro-iris-analysis>
Welcome to the plotly-dash-vizro wiki!

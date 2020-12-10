Stackerr
*By Kasey McGee - [Visit Stackerr](https://boiling-hollows-stacker.herokuapp.com/)*

**Table of Contents**
* [Stackerr at a Glance](#stackerr-at-a-glance)
* [Application Architecture & Technologies Used](#application-architecture) 
* [Frontend Overview](#frontend-overview)
* [Backend Overview](#backend-overview)


## Stackerr at a glance
This app is at the core founded off of the [Unsplash](https://unsplash.com/developers) Public API.
Stackerr is a fullstack app that lets the user explore photos and see info about the artists. 

Users can utilize the search functionality to view whatever photos based of the query.

##### Stackerr at a glance
![Stacker Search](https://github.com/Kmcgee92/Stacker/blob/master/Stacker/client/public/Documentation/Readme-Material/stackerr-search.gif)

##### State used for Infinity Browse implementation
```jsx
    const [photos, setPhotos] = useState([])
    const [loading, setLoading] = useState(true)
    const [pageNumber, setPageNumber] = useState(1)
    const [query, setQuery] = useState("latest")
    const [totalPages, setTotalPages] = useState("infinity")
    const perPage = 10
    const pageEnd = useRef()
```
##### Search implementation
```jsx
useEffect(()=> {
      (async () => {
          const res = await fetch(`/api/unsplash/${pageNumber}/${query}/${perPage}`)

          if (res.ok) {
              const data = await res.json()
              setPhotos((p) => [...p, ...data.results])
              setTotalPages(() => [data.total_pages])
          } else {
            throw res
          }
        })()
    },[pageNumber, query])


    
    useEffect(() => {
      if(loading){
        const observer = new IntersectionObserver(entries => {
            if(entries[0].isIntersecting){
              setLoading(!loading)
              loadImages()
            }
          }, {threshold: 1})
          observer.observe(pageEnd.current)
      }
    },[loading])
    const loadImages = () => {
        setTimeout(()=>setPageNumber(prevNum => prevNum + 1), 700)
    }
```
##### Ref on page end to allow load on scroll
```jsx
            <div className={classes.gifLoading}>
                <img 
                className={classes.gifLoading}
                src={loadingGif} 
                alt='Loading Gif' 
                ref={pageEnd}

                />
            </div>
```



## Application Architecture
Full stack application Stackerr, the architecture really shines on the front end. The majority of the logic occurs within front end's [Redux](https://redux.js.org/) store and its interactions with the backend allow for a data-rich browse-page. Stackerr uses the [Material UI framework](https://material-ui.com/) for styling components. 

The backend serves the frontend, responds to frontend requests, acts as an intermediary to serve Unsplash data to the frontend. Postgres was leverage to allow for the addition of user specific albums.

![Stackerr architecture](https://github.com/Kmcgee92/Stacker/blob/master/Stacker/client/public/Documentation/Readme-Material/architecture.png)


## Frontend Overview
#### React
Stackerr is at its core a react application. Utilizing a reuseable photo component and redux to sync up unsplash data-rich api to heavily populate to photo search.

#### Redux
[Redux](https://redux.js.org/) and the [react-redux](https://react-redux.js.org/) library were used to manage application state and make fetch requests to the server for data. Do to the globalization of state. User authentication was managed with Redux as well.

Redux sets information on load about the 'Fellow Stacker', which is the user demo by default if demo is selected. By managing this state in Redux, it provides easy access to the information across components without prop threading.

Redux also allows for ease of scaleability if new features are to be implemented. Additional feature wish-list discussed later in the wiki.
 

## Backend Overview
Stackerr uses an Express server with Postgres as the database. Compared to the frontend, the backend of Stackerr is fairly simple, allowing the front to communicate requests allowing for user input for query as well as dynamically increasing page requests through page scroll refs.
### Backend Technologies Used
#### ExpressJS
[Express](https://expressjs.com/) worked great for implementation server side. This light-framework allowed for ease of route creation as well as session auth in a simple and concise way. The server is just a couple of routes and a connection to the postgres database as well as the unsplash database with a few utilities and middlewares to facilitate this. 

Thanks for reading! ✌🏽
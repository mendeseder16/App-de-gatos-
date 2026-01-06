# Passos para Criar o Aplicativo

1. Configuração do Projeto:
   - Abra o Android Studio e crie um novo projeto.
   - Escolha "Empty Activity".
   - Dê um nome ao seu aplicativo, como "Lista de Imagens de Gatos".

2. Adicionar Dependências:
   Adicione as seguintes dependências no arquivo `build.gradle (Module: app)`:

   ```groovy
   dependencies {
       implementation 'com.squareup.retrofit2:retrofit:2.9.0'
       implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
       implementation 'com.squareup.picasso:picasso:2.71828'
       implementation 'androidx.recyclerview:recyclerview:1.2.1'
   }
   ```

3. Criar Modelos de Dados:
   Crie uma classe de dados para representar a resposta da API.

   ```kotlin
   data class CatImage(
       val url: String
   )
   ```

4. Interface da API:
   Crie uma interface que define os endpoints da API.

   ```kotlin
   import retrofit2.Call
   import retrofit2.http.GET

   interface CatApiService {
       @GET("v1/images/search?limit=10")
       fun getCatImages(): Call<List<CatImage>>
   }
   ```

5. Configurar Retrofit:
   Crie uma classe para configurar o Retrofit.

   ```kotlin
   import retrofit2.Retrofit
   import retrofit2.converter.gson.GsonConverterFactory

   object RetrofitClient {
       private const val BASE_URL = "https://api.thecatapi.com/"

       val instance: CatApiService by lazy {
           val retrofit = Retrofit.Builder()
               .baseUrl(BASE_URL)
               .addConverterFactory(GsonConverterFactory.create())
               .build()
           retrofit.create(CatApiService::class.java)
       }
   }
   ```

6. Criar Layout do Item da RecyclerView:
   No diretório `res/layout`, crie um arquivo chamado `item_cat.xml` para o layout de cada item.

   ```xml
   <ImageView xmlns:android="http://schemas.android.com/apk/res/android"
       android:id="@+id/image_view"
       android:layout_width="match_parent"
       android:layout_height="200dp"
       android:scaleType="centerCrop" />
   ```

7. Criar Adapter para RecyclerView:
   Crie uma classe de adapter para a RecyclerView.

   ```kotlin
   import android.view.LayoutInflater
   import android.view.View
   import android.view.ViewGroup
   import android.widget.ImageView
   import androidx.recyclerview.widget.RecyclerView
   import com.squareup.picasso.Picasso

   class CatImagesAdapter(private val catImages: List<CatImage>) :
       RecyclerView.Adapter<CatImagesAdapter.CatImageViewHolder>() {

       inner class CatImageViewHolder(view: View) : RecyclerView.ViewHolder(view) {
           val imageView: ImageView = view.findViewById(R.id.image_view)
       }

       override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): CatImageViewHolder {
           val view = LayoutInflater.from(parent.context).inflate(R.layout.item_cat, parent, false)
           return CatImageViewHolder(view)
       }

       override fun onBindViewHolder(holder: CatImageViewHolder, position: Int) {
           val catImage = catImages[position]
           Picasso.get().load(catImage.url).into(holder.imageView)
       }

       override fun getItemCount() = catImages.size
   }
   ```

8. Criar Layout Principal:
   No arquivo `activity_main.xml`, crie um layout que contenha uma `RecyclerView`.

   ```xml
   <androidx.recyclerview.widget.RecyclerView
       xmlns:android="http://schemas.android.com/apk/res/android"
       android:id="@+id/recyclerView"
       android:layout_width="match_parent"
       android:layout_height="match_parent" />
   ```

9. Implementar a Lógica no MainActivity:
   Por fim, no arquivo `MainActivity.kt`, implemente a lógica para consumir a API e exibir as imagens.

   ```kotlin
   import android.os.Bundle
   import androidx.appcompat.app.AppCompatActivity
   import androidx.recyclerview.widget.LinearLayoutManager
   import androidx.recyclerview.widget.RecyclerView
   import retrofit2.Call
   import retrofit2.Callback
   import retrofit2.Response

   class MainActivity : AppCompatActivity() {

       private lateinit var recyclerView: RecyclerView
       private lateinit var adapter: CatImagesAdapter

       override fun onCreate(savedInstanceState: Bundle?) {
           super.onCreate(savedInstanceState)
           setContentView(R.layout.activity_main)

           recyclerView = findViewById(R.id.recyclerView)
           recyclerView.layoutManager = LinearLayoutManager(this)

           fetchCatImages()
       }

       private fun fetchCatImages() {
           RetrofitClient.instance.getCatImages().enqueue(object : Callback<List<CatImage>> {
               override fun onResponse(call: Call<List<CatImage>>, response: Response<List<CatImage>>) {
                   response.body()?.let {
                       adapter = CatImagesAdapter(it)
                       recyclerView.adapter = adapter
                   }
               }

               override fun onFailure(call: Call<List<CatImage>>, t: Throwable) {
                   // Tratar erro
               }
           })
       }
   }
   ```

# Executar o Aplicativo

- Conecte um dispositivo Android ou inicie um emulador.
- Compile e execute o aplicativo a partir do Android Studio.

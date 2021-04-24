# Реализация задания от Егора

## Задание

Создание папки для файлов в scientific; создать модель с полями: user_id, path; Прописать логику, которая будет в папке создавать файл, а в бд - путь.

## Реализация

### Модель БД для хранения файлов
Краткое описание структуры:
* id          - Primary Key
* owner       - ID владельца файла
* file_uuid   - UUID файла. Имя файла в файловой системе
* file_name   - Оригинальное имя файла с расширением

models.py
```
class Files(models.Model):
    owner = models.TextField()
    file_uuid = models.TextField()
    file_name = models.TextField()
```

### 

Полезная статья: [File Uploads](https://vk.com/away.php?to=https%3A%2F%2Fdocs.djangoproject.com%2Fen%2F3.2%2Ftopics%2Fhttp%2Ffile-uploads%2F&cc_key=)

Здесь мы прописали, что поступает POST-запрос с загрузкой файла. try/except пишем просто пишем, чтобы в случае чего выдать ошибку. 

Мы перебираем в этом словаре имя файла и handle на файл, здесь owner - это владелец файла (прописали пока так, ибо пользователей пока нет). Потом мы открываем на запись этот файл (в директорию файлов, указанных в settings.py) и файл uuid - мы начинаем "побайтово" записывать этот файл chunk-ами, которые приходят из handle.

После этого файл уже на сервере. Создаем новую строчку в БД, присылаем ей owner-а, название файла, загруженного пользователем, и uuid, сгенерированного для файла, и сохраняем. 

views.py

```
@api_view(['GET', 'POST'])
def add_file(request):
    if request.method == 'POST':
        try:
            for (file_name, f) in request.FILES.items():
                owner = 123 # REPLACE IT
                file_uuid = str(uuid4())
                with open(FILES_DIR + file_uuid, 'wb+') as destination:
                    for chunk in f.chunks():
                        destination.write(chunk)
                
                db_record = Files()
                db_record.owner = owner
                db_record.file_name = file_name
                db_record.file_uuid = file_uuid
                db_record.save()
            return JsonResponse({'UUID': file_uuid}, status=status.HTTP_201_CREATED)
        except:
            return JsonResponse(status=status.HTTP_400_BAD_REQUEST)
    elif request.method == 'GET':
        return JsonResponse({'Method': 'add_file'})
```

settings.py

```
...
FILES_DIR = '/documents/'
```

### Добавлены паттерны (на всякий случай пропишу)

urls.py

```
urlpatterns = [
    ...
    path('science/upload/', views.add_file),
]
```

![Wow!](https://i.pinimg.com/originals/3f/66/64/3f666478b6e9733100b7adf12a0737d3.jpg)
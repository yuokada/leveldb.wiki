Welcome to the leveldb wiki!


-----------

## 2018/06/27

- **leveldb-api** を読んだ。

  - インターフェイスが中心なので実装を読みながら戻ってくれば良い

- **DBFactory.java** の実装に注目

  ```java
  public interface DBFactory
  {
      DB open(File path, Options options)
              throws IOException;

      void destroy(File path, Options options)
              throws IOException;

      void repair(File path, Options options)
              throws IOException;
  }
  ```

- **ApiTest.java** にデバッガを仕込んで動かしながら動作を見ていく。

  ```java
  public class ApiTest
  {
      private final File databaseDir = FileUtils.createTempDir("leveldb");
  
      @Test
      public void testCompaction()
              throws IOException, DBException
      {
          Options options = new Options().createIfMissing(true).compressionType(CompressionType.NONE);
  
          File path = getTestDirectory("testCompaction");
          DB db = factory.open(path, options);
  
          System.out.println("Adding");
          for (int i = 0; i < 1000 * 1000; i++) {
              if (i % 100000 == 0) {
                  System.out.println("  at: " + i);
              }
              db.put(bytes("key" + i), bytes("value" + i));
          }
  
          db.close();
          db = factory.open(path, options);
  
          System.out.println("Deleting");
          for (int i = 0; i < 1000 * 1000; i++) {
              if (i % 100000 == 0) {
                  System.out.println("  at: " + i);
              }
              db.delete(bytes("key" + i));
          }
  
          db.close();
          db = factory.open(path, options);
  
          System.out.println("Adding");
          for (int i = 0; i < 1000 * 1000; i++) {
              if (i % 100000 == 0) {
                  System.out.println("  at: " + i);
              }
              db.put(bytes("key" + i), bytes("value" + i));
          }
  
          db.close();
      }
  
  }
  ```
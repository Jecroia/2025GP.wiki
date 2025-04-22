# 3-1 파일선택 기능 및 기타 수정

## 사용 기술 및 환경

   * 개발 환경: Android Studio
   * 개발 언어: Kotlin
   * 주요 사용 라이브러리: MuPDF 

## 추가 기능 구현

   * seekbar 상단으로 이동
   * 스크롤한 커서 바로 밑으로 미리보기 썸네일 위치 이동 기능(따라 움직이기)
   * 짧은 터치 시에는 썸네일이 나오지 않게 막음
   * Lrucahce를 사용해서 썸네일 미리보기 캐시로 저장 후 중복렌더링 방지

## 테스트 결과

https://github.com/user-attachments/assets/93a1dc12-f19e-406a-a842-fefc26adb319


상단 툴바 바로 밑으로 seekbar 이동. 커서를 따라 미리보기 이동 성공.

Lrucache를 사용해서 미리보기 렌더링 속도 지연이 현저히 감소

## 추후 추가 예정

* 재생 기능 추가를 위해 midi파일의 정보를 활용할 수 있는 기능 추가
* seekbar on/off 버튼 마저 구현
* 

## midi 파일을 활용할 예제 소스코드 공부
* MediaPlayer를 이용 midi파일 로딩 기능

```
val mediaPlayer = MediaPlayer()
mediaPlayer.setDataSource(midiFilePath) // 로컬 파일 경로
mediaPlayer.prepare()
mediaPlayer.start()
```

*총 재생시간 가져오기

```
val totalDuration = mediaPlayer.duration // 단위: ms
```

* 페이지 자동넘김 기본 예제

```
val pageCount = document!!.countPages()
val pageDuration = totalDuration / pageCount // 각 페이지 당 시간 (ms)
```

* Handler coroutine을 통해 페이지 전환 예제

```
val handler = Handler(Looper.getMainLooper())
var currentPage = 0

val runnable = object : Runnable {
    override fun run() {
        if (currentPage < pageCount) {
            viewPager.setCurrentItem(currentPage++, true)
            handler.postDelayed(this, pageDuration.toLong())
        }
    }
}

handler.postDelayed(runnable, pageDuration.toLong())

```

* 재생 종료

```
mediaPlayer.setOnCompletionListener {
    handler.removeCallbacks(runnable)
    currentPage = 0
}
```

-> 재생 기능에 있어서 싱크 조절 기능의 필요성이 생김( midi에 있는 총 재생 길이가 정확하지 않을 가능성이 존재함)

## 재생 기능에 대해 필요한 아이디어 추가

<img width="350" alt="image" src="https://github.com/user-attachments/assets/4172f5cb-3604-41d2-82d6-059fc5b7a48a" />

![image](https://github.com/user-attachments/assets/2c845646-9685-48d9-871b-16c0d04b9c50)

![image](https://github.com/user-attachments/assets/116404ef-843c-49a7-9d27-0acf809abab4)

-> 재생바로 현 상황 표기 외에 재생 버튼을 누른 직후 딜레이 설정 기능 및 싱크 조정 기능이 추가할 필요성을 느낌

### 재생 기능 개발을 위해 pdf-> midi파일 변환으로 예제 파일 얻기

* MuseScore

<img width="661" alt="KakaoTalk_20250416_090640927" src="https://github.com/user-attachments/assets/71a4b7a2-7aa4-48d5-884b-bfa66de61816" />

<img width="1348" alt="KakaoTalk_20250416_090520195" src="https://github.com/user-attachments/assets/c68ac396-109e-4509-8647-1b026a970a6c" />

<img width="1520" alt="KakaoTalk_20250416_090600946" src="https://github.com/user-attachments/assets/5fc14ea8-3915-4174-88e8-2b3f04f2aaed" />

악보의 일부가 사라지거나 규격이 맞지않으면 다음으로 넘겨버림. 10%의 음표가 사라진상태로 로딩

* scanscore

<img width="349" alt="KakaoTalk_20250416_084011966" src="https://github.com/user-attachments/assets/f58398de-f6aa-46e9-b322-abe6b3fc7041" />

<img width="376" alt="KakaoTalk_20250416_084817812" src="https://github.com/user-attachments/assets/d23fa0cf-073a-435a-8731-0f6781cd5056" />

->로딩은 99% 가능하고 일부수정으로 원본 복원이 가능하나 유료 결제시에만 midi파일 및 Musicxml 파일 변환 가능

* PhotoScore
<img width="280" alt="KakaoTalk_20250416_084750630" src="https://github.com/user-attachments/assets/18a7c80d-d7fb-433a-8895-e1eb4728071c" />

->scanscore과 비슷하게 로딩은 99% 가능하고 원본 복원이 가능하나 유료 결제시에만 Musicxml 파일 변환 가능

-> 추후 ai사용 툴을 더 찾아보거나 유료 프로그램 한 가지를 구매해서 사용해야 할 수도 있음

## 참고 자료

[mupdf](https://github.com/ArtifexSoftware/mupdf)

[mupdf example](https://github.com/ArtifexSoftware/mupdf/tree/master/platform/java/example)

[code](https://github.com/Jecroia/2025GP)
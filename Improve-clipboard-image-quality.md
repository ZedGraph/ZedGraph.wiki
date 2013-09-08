The built-in copy to clipboard function for the [ZedGraphControl](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_ZedGraphControl.htm) copies a bitmap to the clipboard with the same height and width as the currently displayed control.  To improve the quality of the clipboard image, you have a couple choices; you can either improve the bitmap resolution, or you can place a metafile on the clipboard.

## Place a metafile on the clipboard

Rather than a bitmap (storing all the pixels like a photograph), a clipboard metafile stores the drawing commands.  This makes the metafile able to rescale the image to virtually any size without looking jaggy or coarse.  Implementing this is a little bit trickier than a bitmap because the .net clipboard format has changed, and Word, etc. don't recognize the new format. See the [Microsoft article](http://support.microsoft.com/?id=323530) for details.  To workaround it, you skip the .NET clipboard commands and put the metafile on the clipboard "the old-fashioned way."

The following code implements this workaround:

Sample Code in C# 

```csharp
private void CopyToClip( GraphPane thePane )
{
    Graphics g = this.CreateGraphics();
    IntPtr hdc = g.GetHdc();
    Metafile metaFile = new Metafile( hdc, EmfType.EmfOnly );
    g.ReleaseHdc( hdc );
    g.Dispose();

    Graphics gMeta = Graphics.FromImage( metaFile );
    thePane.Draw( gMeta );
    gMeta.Dispose();

    ClipboardMetafileHelper.PutEnhMetafileOnClipboard( this.Handle, metaFile );

    MessageBox.Show( "Copied to ClipBoard" );
}

public class ClipboardMetafileHelper
{
    [DllImport("user32.dll")]
    static extern bool OpenClipboard(IntPtr hWndNewOwner);
    [DllImport("user32.dll")]
    static extern bool EmptyClipboard();
    [DllImport("user32.dll")]
    static extern IntPtr SetClipboardData(uint uFormat, IntPtr hMem);
    [DllImport("user32.dll")]
    static extern bool CloseClipboard();
    [DllImport("gdi32.dll")]
    static extern IntPtr CopyEnhMetaFile(IntPtr hemfSrc, IntPtr hNULL);
    [DllImport("gdi32.dll")]
    static extern bool DeleteEnhMetaFile(IntPtr hemf);

    // Metafile mf is set to a state that is not valid inside this function.
    static public bool PutEnhMetafileOnClipboard( IntPtr hWnd, Metafile mf )
    {
        bool bResult = false;
        IntPtr hEMF, hEMF2;
        hEMF = mf.GetHenhmetafile(); // invalidates mf
        if( ! hEMF.Equals( new IntPtr(0) ) )
        {
            hEMF2 = CopyEnhMetaFile( hEMF, new IntPtr(0) );
            if( ! hEMF2.Equals( new IntPtr(0) ) )
            {
                if( OpenClipboard( hWnd ) )
                {
                    if( EmptyClipboard() )
                    {
                        IntPtr hRes = SetClipboardData( 14 /*CF_ENHMETAFILE*/, hEMF2 );
                        bResult = hRes.Equals( hEMF2 );
                        CloseClipboard();
                    }
                }
            }
            DeleteEnhMetaFile( hEMF );
        }
        return bResult;
    }
}
```


Sample Code in VB : 

```vb.net

Imports System.Drawing

    Public Sub CopyToClip(ByVal thePane As GraphPane)

        Dim g As Graphics = Me.CreateGraphics()
        Dim hdc As System.IntPtr = g.GetHdc()
        Dim metaFile As New Imaging.Metafile(hdc, Imaging.EmfType.EmfOnly)

        g.ReleaseHdc(hdc)
        g.Dispose()

        Dim gMeta As Graphics = Graphics.FromImage(metaFile)
        thePane.Draw(gMeta)
        gMeta.Dispose()

        ClipboardMetafileHelper.PutEnhMetafileOnClipboard(Me.Handle, metaFile)

        MessageBox.Show("Copied to ClipBoard")

    End Sub



Imports System.Drawing
Imports System.Runtime.InteropServices

Public Class ClipboardMetafileHelper
    <DllImport("user32.dll", EntryPoint:="OpenClipboard", _
       SetLastError:=True, ExactSpelling:=True, CallingConvention:=CallingConvention.StdCall)> _
    Public Shared Function OpenClipboard(ByVal hWnd As IntPtr) As Boolean
    End Function
    <DllImport("user32.dll", EntryPoint:="EmptyClipboard", _
       SetLastError:=True, ExactSpelling:=True, CallingConvention:=CallingConvention.StdCall)> _
    Public Shared Function EmptyClipboard() As Boolean
    End Function
    <DllImport("user32.dll", EntryPoint:="SetClipboardData", _
       SetLastError:=True, ExactSpelling:=True, CallingConvention:=CallingConvention.StdCall)> _
    Public Shared Function SetClipboardData(ByVal uFormat As Integer, ByVal hWnd As IntPtr) As IntPtr
    End Function
    <DllImport("user32.dll", EntryPoint:="CloseClipboard", _
       SetLastError:=True, ExactSpelling:=True, CallingConvention:=CallingConvention.StdCall)> _
    Public Shared Function CloseClipboard() As Boolean
    End Function
    <DllImport("gdi32.dll", EntryPoint:="CopyEnhMetaFileA", _
       SetLastError:=True, ExactSpelling:=True, CallingConvention:=CallingConvention.StdCall)> _
    Public Shared Function CopyEnhMetaFile(ByVal hemfSrc As IntPtr, ByVal hNULL As IntPtr) As IntPtr
    End Function
    <DllImport("gdi32.dll", EntryPoint:="DeleteEnhMetaFile", _
       SetLastError:=True, ExactSpelling:=True, CallingConvention:=CallingConvention.StdCall)> _
    Public Shared Function DeleteEnhMetaFile(ByVal hemfSrc As IntPtr) As Boolean
    End Function

    ' Metafile mf is set to a state that is not valid inside this function.
    Public Shared Function PutEnhMetafileOnClipboard(ByVal hWnd As IntPtr, ByVal mf As Imaging.Metafile) As Boolean
        Dim bResult As New Boolean()
        bResult = False
        Dim hEMF, hEMF2 As IntPtr
        hEMF = mf.GetHenhmetafile() ' invalidates mf
        If Not hEMF.Equals(New IntPtr(0)) Then
            hEMF2 = CopyEnhMetaFile(hEMF, New IntPtr(0))
            If Not hEMF2.Equals(New IntPtr(0)) Then
                If OpenClipboard(hWnd) Then
                    If EmptyClipboard() Then
                        Dim hRes As IntPtr
                        hRes = SetClipboardData(14, hEMF2)    ' 14 == CF_ENHMETAFILE
                        bResult = hRes.Equals(hEMF2)
                        CloseClipboard()
                    End If
                End If
            End If
            DeleteEnhMetaFile(hEMF)
        End If
        Return bResult
    End Function

End Class

```


This approach is a bit ugly, and I've also found it to be a little bit flaky. Your mileage may vary...

Be aware : fonts do look better but fancy line styles (like dot / dash) as well as alpha-level color transparency are not properly handled with MetaFile format. Anti-aliasing also seems to be switched off. 

A better WYSIWYG strategy could be to automatically double the size of your graph, copy the image to the clipboard then reduce graph size. This will dramatically increase image quality (...but also file size!)
